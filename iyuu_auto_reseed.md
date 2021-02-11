## iyuu_auto_reseed

Iyuu 自动辅种

IYUUAutoReseed：<https://github.com/ledccn/IYUUAutoReseed>

需在 <http://api.iyuu.cn/docs.php?service=App.User.Login&detail=1&type=fold> 绑定登陆

需配合 from_qbittorrent_mod 获取种子信息，并保证 from_qbittorrent_mod 执行优先级高于 iyuu_auto_reseed

```yaml
    iyuu_auto_reseed:
      iyuu: <token>
      passkeys:
        <site_name>: <passkey>
        <site_name>: # hd hdarea hdchina hdsky hdcity hdhome pthome hddolby
          cookie: <cookie>
```
* hd hdarea hdchina hdsky hdcity hdhome pthome hddolby 需要填写 cookie