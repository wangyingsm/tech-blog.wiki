# Test

```js
// 请求、响应、请求参数
let req = context.request;
let res = context.response;
let query = req.parsedUrl.query;
// onError函数，返回500
let onError = msg => {
    res.writeHead(500, {
        'content-type': 'text/plain; charset=utf-8'
    });
    res.end(msg.message || msg)
};
// url错误
if (!query.url || /^(https?:)?[/]{2}/.test(query.url)) {
    onError('url must relative to /');
    return;
}
// 用户实名核验等级获取（此处嵌入了业务代码！）函数
let getLevel = level => {
    if (level && (level[0] === 'L' || level[0] === 'l')) {
        return parseInt(level.substr(1));
    }
    return 0;
};
// 组成北京CA的token请求
let tokenReq = {
    client_id: rule.bjca_client_id,
    client_secret: rule.bjca_client_secret,
    code: query.code,
    scope: 'all',
    redirect_uri: 'http://' + req.headers.host + query.url,
    grant_type: 'authorization_code',
};
// 异步函数
async function func() {
    // 北京CA获取token地址
    let tokenUrl = rule.bjcaServer + '/oauth2/access_token?'
        + rf.require('querystring').stringify(tokenReq);
    // 访问北京CA服务器获得token和用户信息
    let tokenData = await rf.http.post(tokenUrl);
    let info = await rf.http.get(rule.bjcaServer + '/oauth2/tokeninfo?access_token='
        + tokenData.access_token);
    rf.writeLog('bjca', [tokenUrl, JSON.stringify(tokenData),
        JSON.stringify(info)]);
    // 北京CA返回错误
    if (!info.userobj) {
        onError('bjca返回错误, 错误码:' + info.error_code + ', 错误信息: ' + info.error_msg);
        return;
    }
    // 设置用户信息中对应的数据
    let user = info.userobj;
    let useraddressitem = user.extproperties.find(i => /address=/.test(i));
    let useraddress = useraddressitem ? useraddressitem.substr(8) : '';
    let accout_typeitem = user.extproperties.find(i => /accout_type=/.test(i));
    let accout_type = accout_typeitem ? accout_typeitem.substr(12) : '';
    let userlinkpersoncodeitem = user.extproperties.find(i => /link_person_code=/.test(i));
    let link_person_cid = userlinkpersoncodeitem ? userlinkpersoncodeitem.substr(17): '';
    let userlinkpersontypeitem = user.extproperties.find(i => /link_person_type=/.test(i));
    let link_person_ctype = userlinkpersontypeitem ? userlinkpersontypeitem.substr(17): '';
    let login_type = 'unknown';
    // 根据账户类型设置登录类型，业务代码
    switch (accout_type) {
    case '1':
        login_type = 'password';    // 密码登录
        break;
    case '2':
        login_type = 'ca';  // 数字证书登录
        break;
    case '3':
        login_type = 'yss'; // 粤省事登录
        break;
    default:
        login_type = 'unknown';
        break;
    }
    // 使用用户信息组成sd变量
    let sd = {
        ctype: user.idcardtype,
        cid: user.idcardnumber,
        account: user.uid,
        name: user.cn,
        uid: user.useridcode,
        mobile: user.telephonenumber,
        level: user.creditable_level_of_account,
        account_type: user.usertype === '1' ? 'human' : 'corp',
        address: useraddress,
        login_type: login_type,
        face_time: 0,
        realname_time: 0,
        realname_checked: getLevel(user.creditable_level_of_account) >= 2 ? 1 : 0,
        link_person_name: user.link_person_name,
        link_person_cid: link_person_cid,
        link_person_ctype: link_person_ctype,
        tokenid: user.tokenid,
        corp: null
    };
    let tifUid = 'bjca:' + user.useridcode;
    // 如果用户实名认证且证件类型是‘10’，业务代码
    // 调用账户和设置用户地址将信息写入tifsso中
    if (sd.realname_checked == 1 && sd.ctype == '10') {
        sd.realname_time = Date.now();
        let tifInfo = await rf.http.post(rule.accountUrl, {
            appid: 'bjca',
            openid: 'bjca:' + user.useridcode
        }, {
            'x-tif-paasid': 'tif'
        }, {}, rule.tifToken);
        if (tifInfo.errcode == 0) {
            tifUid = tifInfo.data.uid;
        } else {
            let setuser = await rf.http.post(rule.setUserUrl, {
                appid: 'bjca',
                openid: 'bjca:' + user.useridcode,
                unionid: 'bjca:' + user.useridcode,
                cid: sd.cid,
                name: sd.name
            }, {
                'x-tif-paasid': 'tif'
            }, {}, rule.tifToken);
            if (setuser.errcode == 0) {
                tifUid = setuser.data.uid;
            }
        }
    }
    sd.tif_uid = tifUid;
    // 企业法人账户，将企业法人对应信息放在sd的corp中
    if (info.pareobj) {
        let corp = info.pareobj;
        let corpaddressitem = corp.extproperties.find(i => /address=/.test(i));
        let corpaddress = corpaddressitem ? corpaddressitem.substr(8) : '';
        sd.corp = {
            name: corp.cn,
            account: corp.uid,
            uid: corp.useridcode, ctype: corp.idcardtype,
            cid: corp.idcardnumber,
            social_credit_code: corp.idcardtype == '49' ? corp.idcardnumber : '',
            address: corpaddress, mobile: corp.telephonenumber,
            role_type: 'parent_linked',
            level: corp.creditable_level_of_account, 
        }
    }
    // 获得合适的tokenid
    let id = user.tokenid;
    if (!id) {
        id = rf.uuid();
    } 
    if (id.indexOf('@') > -1) {
        id = id.substring(0, id.indexOf('@'))
    }
    sd.tokenid = id
    // 请求头部参数
    let reqHeaders = {
        'Accept': 'application/json',
        'Content-Type': 'application/json'
    };
    // 访问设置用户信息接口，将sd数据写入tifsso
    rf.http.request({
        method: 'POST',
        url: 'http://127.0.0.1/tif/sso/session/setuserinfo',
        data: JSON.stringify(sd),
        headers: reqHeaders
    }).then(function(ret) {
        let obj = ret.data;
        if (obj.errcode == 0 ) {
            // 成功，返回客户端302跳转
            let domain=req.headers['host'];
            if (domain.indexOf('www.') >= 0){
                domain = domain.substr(3);
            }else{
                domain = '.' + domain;
            }
            let sessionid = obj.data.sessionid;
            res.writeHead(302, {
                Location: query.url,
                'Set-Cookie': `tif_ssoid=${sessionid};domain=${domain};path=/;HttpOnly`
            });
            res.end();
        } else {
            onError(obj.errmsg);
        }
    });
}
// 调用异步函数
return func().catch(e => onError(obj.errmsg));
```