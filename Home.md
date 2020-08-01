## flexget_qbittorrent_mod
这原本是一个 Flexget 的 qBittorrent插件，因为懒得开新项目，已经变成大杂烩了

PS：对于大部分人而言 iyuu(辅种) amt(删种) flexget-nexusphp(筛选免费钟) qiandao(签到) 已经完全够用了，pt吧内也有很详尽的教程。这个大杂烩是为了实现我自己需求的全自动化，只为能用就好，并没有想着朝简单易用的方向发展。

在使用这个又复杂、教程又烂的大杂烩之前，请三思。

tg: <https://t.me/flexget_qbittorrent_mod>

qq群: 1128215750

目前实现的功能有：
- 下载、修改、删除种子：<https://github.com/IvonWei/flexget_qbittorrent_mod/wiki/qbittorrent_mod>
- 获取qbittorrent种子列表: <https://github.com/IvonWei/flexget_qbittorrent_mod/wiki/from_qbittorrent>
- 辅种：<https://github.com/IvonWei/flexget_qbittorrent_mod/wiki/iyuu_auto_reseed>
- 自动签到: <https://github.com/IvonWei/flexget_qbittorrent_mod/wiki/auto_sign_in>
- 企业微信消息推送：<https://github.com/IvonWei/flexget_qbittorrent_mod/wiki/wechat_work>

参考：

- IYUUAutoReseed：<https://github.com/ledccn/IYUUAutoReseed>

- qBittorrent-Web-API：<https://github.com/qbittorrent/qBittorrent/wiki/WebUI-API-(qBittorrent-4.1)>

### 系统需求
- qBittorrent 4.1.4+
- Flexget 3.0.19+
- Python 3 (python-telegram-bot brotli selenium baidu-aip pillow)
- selenium/standalone-chrome

### 测试环境（全docker环境）
- qBittorrent 4.2.5
- Flexget 3.1.57
- Python 3.8 (python-telegram-bot brotli selenium baidu-aip pillow)
- selenium/standalone-chrome

### 安装插件
- 下载插件 [releases](https://github.com/IvonWei/flexget_qbittorrent_mod/releases/latest/download/dist.zip)
- 在Flexget配置文件夹下新建plugins文件夹，例如：
```
~/.flexget/plugins/  # Linux
C:\Users\<YOURUSER>\flexget\plugins\  # Windows
```
- 将所有的 .py 文件 与 ptsites 文件夹 解压至plugins
- 若启用了Web-UI或守护进程，则重启flexget重新加载配置

### flexget镜像(无插件)
#### dockerhub
- <https://hub.docker.com/r/madwind/flexget>

#### 自建flexget镜像
- 运行image-builder\build.sh 生成镜像，容器参数参考 image-builder\docker-compose.yml

```yaml
  flexget:
    image: ivonwei/flexget
    container_name: flexget
    environment:
      FG_WEBUI_PASSWD: 12nfo34ivc043iv9
      FG_LOG_LEVEL: INFO
      TZ: Asia/Shanghai
    volumes:
      - <path for config files>:/root/.flexget/config
      - <path for data files>:/downloads
    ports:
      - "3539:3539"
```

### 配置模板
更多配置可以学习Flexget官方文档

config_example.yml是我当前正在使用的配置，仅供参考

```yaml
web_server:
  bind: 0.0.0.0
  #web监听端口
  port: 3539

#变量
variables:
  headers:
    user_agent: 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.61 Safari/537.36'

templates:
  #从qBittorrent获取数据
  from_qbittorrent_template:
    from_qbittorrent_mod:
      host: qbittorrent.example.com
      port: 443
      use_ssl: yes
      username: xxxxxxxx
      password: xxxxxxxx

  #基础
  qbittorrent_base_template:
    qbittorrent_mod:
      host: qbittorrent.example.com
      port: 443
      #非https请设置为 no
      use_ssl: yes
      username: xxxxxxxx
      password: xxxxxxxx

  #添加
  qbittorrent_add_template:
    qbittorrent_mod:
      action:
        add:
          #当限速低于 8MiB 时 拒绝新种子
          reject_on_dl_limit: 8388608 
          #当下载速度大于 6MiB 时 拒绝新种子
          reject_on_dl_speed: 6291456
          #分类
          category: Rss
          #自动管理种子
          autoTMM: yes
  
  #修改
  qbittorrent_modify_template:
    qbittorrent_mod:
      action:
        modify:
          #根据tracker添加种子标签
          tag_by_tracker: yes
          #批量替换tracker 例如把http替换成https (需要完全匹配)
          replace_trackers:
            'http://tracker.pt1.com/announce.php?passkey=xxxxxxxxxxxxxx': 'https://tracker.pt1.com/announce.php?passkey=xxxxxxxxxxxxxx'

  #恢复
  qbittorrent_resume_template:
    qbittorrent_mod:
      action:
        resume:
          #如果保存路径上没有种子在正常做种，则重新校验种子，配合跳检，将种子还原成0进度状态
          recheck_torrents: true

  #删除
  qbittorrent_delete_template:
    qbittorrent_mod:
      action:
        remove:
          #array: 检查pt1,pt2的种子，全部满足删除条件则删除，包括辅种
          check_reseed:
            - pt1
            - pt2
          #删种同时数据
          delete_files: true
          #磁盘剩余空间小于10GiB时，才执行删除
          keep_disk_space: 10
          #删除成功后限制下载速度为8MiB
          dl_limit_on_succeeded: 8388608
          #如执行任务后空间小于keep_disk_space，则自动限速为 (剩余空间 / dl_limit_interval) KiB/s, 不超过dl_limit_on_succeeded
          #单位：秒
          dl_limit_interval: 900

schedules:
  - tasks: [xxxx, xxxx, rss_download]
    interval:
      #1分钟
      minutes: 1

  - tasks: [reseed, resume, delete, modify]
    interval:
      minutes: 5

  - tasks: [xxxxx]
    interval:
      minutes: 10

  - tasks: [sign_in, warner]
    schedule:
      #8点到23点 每小时执行一次
      hour: 8-23/1


#任务列表
tasks:
  rss1:
    #官方插件：rss 订阅链接
    rss:
      url: https://pt1.com/rss
      #官方说这样会提高速度
      all_entries: no
    no_entries_ok: yes
    #官方插件：regexp 过滤器 接受带有 CCTV 字样的种子
    regexp:
      accept:
        - CCTV
      from: title
    #基础+添加种子（模板配置会自动合并）
    template: 
      - qbittorrent_base_template
      - qbittorrent_add_template
  
  rss2:
    # 相同过滤条件的rss可以放到一个inputs下
    inputs:
      - rss: https://pt1.com/rss
      - rss: https://pt2.com/rss
    #官方插件：accept_all 过滤器 接受全部
    accept_all: yes
    template:
      - qbittorrent_base_template
      - qbittorrent_add_template    

  pt3:
    #网页获取下载数据 需要有css选择器知识 以下是打开碟片的置顶种子设置
    html_rss:
      url: https://pt3.com/torrents.php
      headers:
        cookie: 'xxxxxxxxxxxxxxxxxx'
        user-agent: '{? headers.user_agent ?}'
      #用于下载种子时的附件信息 v0.3.2 修改
      #以 "&" 开头时附加在下载链接之后，否则使用 urljoin 方式拼接
      params: '&passkey=xxxxxxxxxxxxx'
      #组件选择器
      root_element_selector: '#form_torrent > table > tbody > tr.topdown_bg'
      #以下配置基于上面 组件选择器 匹配到的组件做二次匹配
      fields:
        #标题（必选）
        #为 entry 增加 title 属性 值为 匹配到的组件下的 title 属性
        title:
          #二次选择器
          element_selector: 'a[href*="details.php"]'
          #提取属性
          attribute: title
        #链接（必选）
        #为 entry 增加 url 属性 值为 匹配到的组件下的 href 属性
        url:
          element_selector: 'a[href*="download.php"]'
          attribute: href
        #除title url属性为必选，其它可自由添加用于过滤
        #示例 增加促销信息
        #为 entry 增加 promotion 属性 值为 匹配到的组件下的 alt 属性
        promotion:
          element_selector: 'div[style="padding-bottom: 5px"] > img'
          attribute: alt
    no_entries_ok: yes
    #如果promotion带有 Free则接受
    if:
      - promotion in ['Free']: accept
    template: 
      - qbittorrent_base_template
      - qbittorrent_add_template

  #自动辅种 使用 IYUU 提供的接口
  reseed:
    #优先级 1
    priority: 1
    iyuu_auto_reseed:
      #IYUU token 获取方法请查阅顶部介绍的 IYUUAutoReseed 项目
      iyuu: xxxxxxxxxxxxxxxxxxxx
      #站点密钥
      passkeys:
        #key: 站点域名包含字符串 value:密钥
        #例 pt123.xyz
        pt123: xxxxxxxxxxxxxxxxxxxx
        # abc456.cn
        abc456: xxxxxxxxxxxxxxxxxxxx
      #获取辅种数据的客户端
      qbittorrent_ressed:
        host: qbittorrent.example.com
        port: 443
        use_ssl: true
        username: admin
        password: 123456789xx
    accept_all: yes
    #只拒绝相同url的种子
    seen:
      fields:
        - url
    qbittorrent_mod:
      action:
        add:
          #忽略reject_on_dl_limit 始终添加
          reject_on_dl_limit: no
          #忽略reject_on_dl_speed 始终添加
          reject_on_dl_speed: no
          #跳过校验
          skip_checking: true
    template:
      - qbittorrent_base_template
      - qbittorrent_add_template

  #自动开始
  resume:
    priority: 2
    disable: [seen, seen_info_hash, retry_failed]
    if:
      #选择进度100%、暂停状态、并且从未下载过数据，1小时内（防止停止任务后又重新开始）添加的的种子
      - qbittorrent_state == 'pausedUP' and qbittorrent_downloaded == 0 and qbittorrent_added_on > now - timedelta(hours=1): accept
    template:
      - from_qbittorrent_template
      - qbittorrent_base_template
      - qbittorrent_resume_template

  #自动删种
  delete:
    priority: 3
    #官方插件：disable 关闭任务记录 失败重试
    disable: [seen, seen_info_hash, retry_failed]
    #官方插件： if 过滤器
    if:
      #参考entry属性列表
      #种子在 Rss分类 并且 最后活动时间 < 2天 
      - qbittorrent_category in ['Rss'] and qbittorrent_last_activity < now - timedelta(days=2): accept
      #种子数据丢失 或者 （种子处于未完成的暂停状态 并且 完成大小为0）：一般是辅助失败的种子
      - qbittorrent_state == 'missingFiles' or (qbittorrent_state in ['pausedDL'] and qbittorrent_completed == 0): accept
      #如种子的tag带有 pt1 并且做种时间小于48小时则拒绝 v0.2.9新增:seeding_time share_ratio属性
      - "'pt1' in qbittorrent_tags and qbittorrent_seeding_time<48*60*60": reject
    #官方sort_by插件：按最后活动时间从早到晚排序 优先删除
    sort_by: qbittorrent_last_activity
   template:
      - from_qbittorrent_template
      - qbittorrent_base_template      
      - qbittorrent_delete_template

  #修改种子信息
  modify:
    priority: 4
    disable: [seen, seen_info_hash, retry_failed]
    accept_all: yes
    template:
      - from_qbittorrent_template
      - qbittorrent_base_template
      - qbittorrent_modify_template

  #自动签到
  sign_in:
    auto_sign_in:
      user-agent: '{? headers.user_agent ?}'
      #selenium-chrome远程地址
      command_executor: 'http://xxxxxx:4444/wd/hub'
      #baidu ocr参数
      aipocr_app_id: 'xxxxxxxxx'
      aipocr_api_key: 'xxxxxxxxx'
      aipocr_secret_key: 'xxxxxxxxx'
      #默认所有站点都获取未读消息
      sites:
        #已适配网站（查看ptsites/sites下站点）
        1ptba: 'xxxxxxxxxxxxx'
        #仅访问
        pt1:
          url: http://pt1.com/
          cookie: 'xxxxxxxxxxxxx'
          #获取未读消息 支持NexusPHP Gazelle,默认为NexusPHP
          get_message: no
        #访问签到地址 并使用正则匹配返回信息
        pt2:
          url: https://pt2.com/attendance.php
          cookie: 'xxxxxxxxxx'
          succeed_regex: '这是您的第 .* 次签到，已连续签到 .* 天，本次签到获得 .* 个魔力值。|您今天已经签到过了，请勿重复刷新。'
        #答题签到
        pt3:
          url: https://pt3.com/bakatest.php
          cookie: 'xxxxxxxxx'
          #使用selenium跳过cf盾
          cf: yes
          method: question
          succeed_regex: '连续.*天签到,获得.*点魔力值|今天已经签过到了\(已连续.*天签到\)'
          wrong_regex: '回答错误,失去 1 魔力值,这道题还会再考一次'
        #模拟登录
        pt4:
          url: https://pt4.com/api/check
          #请求方式
          request_method: put
          #登陆地址
          login_url: https://pt4.com/api/auth/signin
          #登陆数据
          login_data:
            usernameOrEmail: 'xxxxxxxxx'
            password: 'xxxxxxxxxxx'
          succeed_regex: '"keepDays":\d+|YOU_ALREADY_CHECK_IN'
        #提交固定数据
        pt5:
          base_url: https://www.pt5.com/torrents.php
          url: https://www.pt5.com/sign_in.php?action=sign_in
          cookie: 'xxxxxxxxxxxxxxxx'
          method: post
          data:
            fixed:
              action: 'sign_in'
          succeed_regex: '已连续签到.*天，此次签到您获得了.*魔力值奖励!|请不要重复签到哦！'
        #提交动态数据
        pt6:
          #获取数据的url
          base_url: https://pt6.com/
          url: https://pt6.com/signed.php
          cookie: 'xxxxxxxxxxxx'
          method: post
          data:
            signed_timestamp: '(?<=signed_timestamp: ")\d{10}'
            signed_token: '(?<=signed_token: ").*(?=")'
          succeed_regex: '<b style="color:green;">已签到</b>|您已连续签到.*天，奖励.*积分，明天继续签到将获得.*积分奖励。'
    accept_all: yes
    retry_failed:
      retry_time_multiplier: no
    seen:
      fields:
        - title
    notify:
      task:
        always_send: false
        message: |+
          {%- if task.accepted -%}
          {%- for group in task.accepted|groupby('task') -%}
          FlexGet has just signed in {{ group.list|length }} sites for task {{ group.grouper }}:
          {% for entry in group.list %}
          {{ loop.index }}: {{ entry.title }} {{ entry.result }}
          {%- if entry.messages|d('') %}
          Messages: {{ entry.messages }}
          {% endif %}
          {%- endfor -%}
          {%- endfor -%}
          {%- endif -%}
          {%- if task.failed %}
          {% for group in task.failed|groupby('task') %}
          The following sites have failed for task {{ group.grouper }}:
          {% for entry in group.list %}
          {{ loop.index }}: {{ entry.title }} Reason: {{ entry.reason|d('unknown') }}
          {%- if entry.messages|d('') %}
          Messages: {{ entry.messages }}
          {% endif %}
          {%- endfor -%}
          {%- endfor -%}
          {%- endif -%}
        via:
          - wechat_work:
             corp_id: 'xxxxxxxxxxxxx'
             #小程序secret
             corp_secret: 'xxxxxxxxxxxxxxx'
             agent_id: 'xxxxxxxxxxxxxxxx'
             #用户id
             to_user: 'xxxxxxxxxxxxxxx'
          - telegram:
              bot_token: xxxxxxxxxxx
              recipients:
                - username: 'xxxxxxxxxxx'

  #服务器状态预警
  warner:
    disable: [seen, seen_info_hash, retry_failed]
    from_qbittorrent_mod:
      #生成一个带有server_state属性的entry
      server_state: yes
    if:
      #server_state 可选参数
      #  "alltime_dl": 67529305436235,
      #  "alltime_ul": 128593516966029,
      #  "average_time_queue": 663,
      #  "connection_status": "connected",
      #  "dht_nodes": 0,
      #  "dl_info_data": 3785088790745,
      #  "dl_info_speed": 6971053,
      #  "dl_rate_limit": 8388608,
      #  "free_space_on_disk": 43182977024,
      #  "global_ratio": "1.90",
      #  "queued_io_jobs": 0,
      #  "queueing": false,
      #  "read_cache_hits": "45.29",
      #  "read_cache_overload": "0",
      #  "refresh_interval": 1500,
      #  "total_buffers_size": 367558656,
      #  "total_peer_connections": 141,
      #  "total_queued_size": 0,
      #  "total_wasted_session": 6118864719,
      #  "up_info_data": 7115470683649,
      #  "up_info_speed": 12400847,
      #  "up_rate_limit": 10485760,
      #  "use_alt_speed_limits": false,
      #  "write_cache_overload": "0"

      #如果剩余空间小于5G
      - 'server_state["free_space_on_disk"] < 5368709120': accept
    template:
      - from_qbittorrent_template
    notify:
      entries:
        message: "Title: {{title}}\nfree_space_on_disk: {{(server_state['free_space_on_disk']/1024/1024/1024)|int}} GiB"
        via:
          - wechat_work:
              corp_id: 'xxxxxxxxxxxxxxxxxxx'
              corp_secret: 'xxxxxxxxxxxxxxxxx'
              agent_id: 'xxxxxxxxxxxxx'
              to_user: 'xxxxxxxxxxx'
          - telegram:
              bot_token: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
              recipients:
                - username: 'xxxxxxxxxx'
```