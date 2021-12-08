## auto_sign_in

自动签到 包含了 签到，读取收件箱未读消息，统计信息 功能

验证码签到功能需安装baidu-aip

统计信息生成图片需安装pandas matplotlib

dmhy签到需要 baidu-aip fuzzywuzzy python-Levenshtein

aipocr参数获取: <https://cloud.baidu.com/doc/OCR/s/dk3iqnq51>
```yaml
    auto_sign_in:
      user-agent: <user-agent>
      max_workers: 4 #线程数
      get_messages: yes #设为no跳过获取未读信息。默认yes
      get_details: yes #设为no跳过获取统计。默认yes
      aipocr:
        app_id: <app_id>
        api_key: <api_key>
        secret_key: <secret_key>
      sites:
        <site_name>: <cookie>
```
### 已适配站点
如 ptsites.sites 目录下存在需要的站点 只需配置相应的 主域名: cookie，例：
```yaml
      sites:
        1ptba: xxxxxxxx
```
但是也有因cookie过期太快，而改用模拟登陆的站点，如以下站点:
```yaml
      sites:
        filelist:
          login:
            username: xxxxxxxx
            password: xxxxxxxx
        ourbits:
          # ourbits 在同时配置了cookie 和 login 时，会忽略login 使用cookie签到
          cookie: xxxxxxxx
          login:
            username: xxxxxxxx
            password: xxxxxxxx
            #二次验证, 扫描二维码得到文本 otpauth://totp/*****:****?secret=[secret_key]&issuer=***** (只取[secret_key]部分)
            secret_key: <secret_key>
        skyey2:
          login:
            username: xxxxxxxx
            password: xxxxxxxx
            #二次验证, 扫描二维码得到文本 otpauth://totp/*****:****?secret=[secret_key]&issuer=***** (只取[secret_key]部分)
            secret_key: <secret_key>
        m-team:
          login:
            username: 'xxxxxxxx'
            password: 'xxxxxxxx'
            #二次验证, 扫描二维码得到文本 otpauth://totp/*****:****?secret=[secret_key]&issuer=***** (只取[secret_key]部分)
            secret_key: <secret_key>

```
dmhy:
```yaml
      sites:
        dmhy:
          username: <username>
          cookie: 'xxxxxxx'
          # 五个字符以上签到留言
          comment: <comment>
          ocr_config:
            # 重试次数
            retry: 10
            # 最低识别字符数
            char_count: 3
            # 最低匹配分数
            score: 50
```
gazellegames:
```yaml
      sites:
        gazellegames:
          cookie: 'xxxxxxx'
          # api key 需要pm 管理申请 (如未申请 api key 请删除该项)
          key: 'xxxxxxx'
          # 用户名 (如未申请 api key 请删除该项)
          name: 'xxxxxxx'
```
### qbittorrent
qbittorrent 信息获取
```yaml
      sites:
        qbittorrent:
            # 为客户端命名
          - name: <qbittorrent_name>
            host: qbittorrent.example.com
            port: 443
            use_ssl: yes
            username: xxxxxxx
            password: xxxxxxx
          - name: <qbittorrent_name2>
            host: qbittorrent2.example.com
            port: 443
            use_ssl: yes
            username: xxxxxxx
            password: xxxxxxx
```

签到结果保存在 entry['result'] 属性中

未读信息保存在 entry['messages'] 属性中

生成的 统计信息 保存在 plugins 目录下 details_report.png

