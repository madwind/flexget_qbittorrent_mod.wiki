## iyuu_auto_reseed

Iyuu 自动辅种

IYUUAutoReseed：<https://github.com/ledccn/IYUUAutoReseed>

第一次使用 Iyuu 需在 <http://api.iyuu.cn/docs.php?service=App.Api.Bind&detail=1&type=fold> 绑定登陆

需配合 from_qbittorrent_mod 获取种子信息，并保证 from_qbittorrent_mod 执行优先级高于 iyuu_auto_reseed

```yaml
    iyuu_auto_reseed:
      iyuu: <token>
      limit: 2 #限制每次任务单站点返回2个辅种
      passkeys:
        <site_name>: <passkey>
        <site_name>: # hd hdarea hdchina hdsky hdcity hdhome pthome hddolby
          cookie: <cookie>
        <site_name>: # hdpost
          rsskey: <rsskey>
```
* hd hdarea hdchina hdsky hdcity hdhome pthome hddolby 需要填写 cookie
* hdpost 需要填写 rsskey