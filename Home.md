# flexget_qbittorrent_mod

**为qBittorrent用户打造的FlexGet插件,支持删种/辅种/筛选免费种子/自动签到等功能**

---

## 前言

这原本是一个 Flexget 的 qBittorrent插件，因为懒得开新项目，已经变成大杂烩了

这个大杂烩是为了实现我自己需求的全自动化，只为能用就好，并没有想着朝简单易用的方向发展。

## 类似项目

> 如果以下项目已经完全够用了，就不需要往下看了，PT吧内有很详尽的教程。**用复杂的方式解决简单的需求并不值得。**

- 辅种: [ledccn/IYUUAutoReseed](https://github.com/ledccn/IYUUAutoReseed)
- 删种: [jerrymakesjelly/autoremove-torrents](https://github.com/jerrymakesjelly/autoremove-torrents)
- 筛选免费种子: [Juszoe/flexget-nexusphp](https://github.com/Juszoe/flexget-nexusphp)
- 自动签到: [binux/qiandao](https://github.com/binux/qiandao)

## 功能

- [下载、修改、删除种子，动态调整连接数](https://github.com/IvonWei/flexget_qbittorrent_mod/wiki/qbittorrent_mod)
- [获取qbittorrent状态、种子列表](https://github.com/IvonWei/flexget_qbittorrent_mod/wiki/from_qbittorrent)
- [自动辅种](https://github.com/IvonWei/flexget_qbittorrent_mod/wiki/iyuu_auto_reseed)
- [自动签到、统计](https://github.com/IvonWei/flexget_qbittorrent_mod/wiki/auto_sign_in)
- [消息推送](https://github.com/IvonWei/flexget_qbittorrent_mod/wiki/wecom)

参考：

- IYUUAutoReseed：<https://github.com/ledccn/IYUUAutoReseed>

- qBittorrent-Web-API：<https://github.com/qbittorrent/qBittorrent/wiki/WebUI-API-(qBittorrent-4.1)>

### 系统需求

- qBittorrent > 4.3.2
- Flexget > 3.1.115 (python-telegram-bot==12.8 chardet baidu-aip pillow pandas matplotlib fuzzywuzzy python-Levenshtein
  pyppeteer pyppeteer_stealth)
- Python >= 3.9

### 安装插件

- 下载插件 [master](https://github.com/IvonWei/flexget_qbittorrent_mod/archive/refs/heads/master.zip)
- 在Flexget的 config 文件夹下新建 plugins 文件夹
- 将所有的 .py 文件 与 ptsites 文件夹 解压至 plugins 下
- 若启用了Web-UI或守护进程，则重启flexget重新加载配置

### flexget镜像(无插件) 二选一即可

#### 1.dockerhub

- <https://hub.docker.com/r/madwind/flexget>

#### 2.自建flexget镜像

- <https://github.com/madwind/Docker-flexget>
- 运行image-builder\build.sh 生成镜像

#### 容器参数

```yaml
  flexget:
    image: madwind/flexget
    container_name: flexget
    environment:
      # 请保证密码足够复杂
      FG_WEBUI_PASSWD: 12nfo34ivc043iv9
      PUID: 1000
      PGID: 1000
      FG_LOG_LEVEL: INFO
      TZ: Asia/Shanghai
    volumes:
      - <path for config files>:/config
      - <path for data files>:/downloads
    ports:
      - "3539:3539"
```
