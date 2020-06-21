## wechat_work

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
```