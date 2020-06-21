#### qbittorrent_mod
#### 添加
```yml
    qbittorrent_mod:
      action:
        add:
          reject_on_dl_limit: 4194304 
          reject_on_dl_speed: 6291456
          category: Rss
          autoTMM: true
```
##### 可用属性
|Property | Type | Description
-|-|-
| reject_on_dl_limit | integer\|boolean | 当前限速低于设定值时 拒绝新种子(设为 no 禁用) 。单位：Byte
| reject_on_dl_speed | integer\|boolean | 当下载速度大于设定值时 拒绝新种子(设为 no 禁用) 。单位：Byte
|savepath  | string | Download folder
|cookie  | string | Cookie sent to download the .torrent file
|category  | string | Category for the torrent
|skip_checking  | string | Skip hash checking. Possible values are true, false (default)
|paused  | string | Add torrents in the paused state. Possible values are true, false (default)
|root_folder  | string | Create the root folder. Possible values are true, false, unset (default)
|rename  | string | Rename torrent
|upLimit  | integer | Set torrent upload speed limit. Unit in bytes/second
|dlLimit  | integer | Set torrent download speed limit. Unit in bytes/second
|autoTMM  | bool | Whether Automatic Torrent Management should be used
|sequentialDownload  | string | Enable sequential download. Possible values are true, false (default)
|firstLastPiecePrio  | string | Prioritize download first last piece. Possible values are true, false (default)

#### 删除
```yml
    qbittorrent_mod:
      action:
        remove:
          check_reseed:
            - pt1
            - pt2
          delete_files: true
          keep_disk_space: 10
          dl_limit_on_succeeded: 8388608
          dl_limit_interval: 900
```
##### 可用属性
|Property | Type | Description
-|-|-
| check_reseed | array\|boolean |no（默认）：所有辅种中只要有一个满足删除条件，就全部删除<br>yes：所有辅种中只要有其中一个不满足条件则放弃删除<br>array：只检查匹配tracker的种子，全部满足就全部删除所有辅种
| delete_files | boolean | 删种同时是否删除数据
| keep_disk_space | integer | 磁盘剩余空间阈值，低于阈值才会执行删除 单位：GiB
| dl_limit_on_succeeded | integer | 删除成功（预计剩余磁盘空间 > keep_disk_space ）后，执行限速（0为不限速）。单位：Byte
| dl_limit_interval | integer | 执行删除后 预计剩余磁盘空间 < keep_disk_space，将下载速度限制为 剩余磁盘空间/dl_limit_interval，用于保证时间内不会将磁盘用尽。单位：秒