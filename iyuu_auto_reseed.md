## iyuu_auto_reseed

Iyuu 自动辅种

IYUUAutoReseed：<https://github.com/ledccn/IYUUAutoReseed>

需在 <http://api.iyuu.cn/docs.php?service=App.User.Login&detail=1&type=fold> 绑定登陆

```yaml
    iyuu_auto_reseed:
      iyuu: <token>
      passkeys:
        <site_name>: <cookie>
        hdcity:
          headers:
            cookie: <cookie>
            user-agent: <user-agent>
      qbittorrent_ressed:
        host: <qbittorrent web path>
        port: <port>
        use_ssl: [yes|no]
        username: <username>
        password: <password>
```
* hdcity 需要填写 cookie 与 user-agent