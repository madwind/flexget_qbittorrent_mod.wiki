## iyuu_auto_reseed

Iyuu 自动辅种

IYUUAutoReseed：<https://github.com/ledccn/IYUUAutoReseed>

第一次使用 Iyuu 需在 <http://api.iyuu.cn/docs.php?service=App.Api.Bind&detail=1&type=fold> 绑定登陆

```yaml
    iyuu_auto_reseed:
      from: # 设置来源 支持 from_qbittorrent_mod, from_transmission, from_deluge
        from_qbittorrent_mod:
          host: xxxx
          port: xxxx
          username: xxxx
          password: xxxx
      # 设置输出格式类型 支持 'qbittorrent_mod', 'transmission', 'deluge'
      # 必须和最后输出客户端类型一致，未设置时默认与来源类型相同，示例为从 qbittorrent 获取种子 输出至 tranmission 辅种
      to: 'transmission'
      token: <token>
      limit: 2 #限制每次任务单站点返回2个辅种
      user-agent: <user-agent>
      # 显示返回辅种的详细信息
      show_detail: yes
      passkeys:
        <site_name>: <passkey>
        <site_name>: # hd hdarea hdchina hdsky hdcity hdhome pthome hddolby
          cookie: <cookie>
        <site_name>: # hdpost
          rsskey: <rsskey>
```
* hd hdarea hdchina hdsky hdcity hdhome pthome hddolby 需要填写 cookie
* hdpost 需要填写 rsskey