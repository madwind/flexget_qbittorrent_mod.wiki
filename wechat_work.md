## wechat_work
企业微信消息发送插件，微信可关注微工作台接收消息，不必安装企业微信

企业微信获取参数：<https://work.weixin.qq.com/api/doc/90000/90135/90665>
```yml
    notify:
      entries:
        message: "Title: {{title}}"
        via:
          - wechat_work:
              corp_id: <corp_id>
              corp_secret: <corp_secret>
              agent_id: <agent_id>
              to_user: <to_user>
              image: 'details_report.png' #发送 plugins 目录 下的 details_report.png 图片
```