## html_rss

从种子列表页构造下载数据，可自定义属性用于过滤种子，例如优惠、做种数、下载人数等等页面提供的一切属性。需要有css选择器知识。

使用前请确认站点允许此类行为

```yml
    html_rss:
      url: <url>
      headers:
        cookie: <cookie>
        user-agent: <user-agent>
      params: <params>
      root_element_selector: <root_element_selector>
      fields:
        title:
          element_selector: <element_selector>
          attribute: <attribute>
        url:
          element_selector: <element_selector>
          attribute: <attribute>
        others:
          element_selector: <element_selector>
          attribute: <attribute>
```

##### 可用属性
|Property | Type | Description
-|-|-
| url| string | 种子列表页url
| headers| dict | headers
| params | string | 当下载速度大于设定值时 拒绝新种子(设为 no 禁用) 。单位：Byte|
| root_element_selector | string | css选择器，选中根列表元素，一般为tr
| fields | dict | 生成entry属性，其中 title 和 url 是必选项

例：

```yml
      fields:
        title: #生成 entry['title'] 属性
          element_selector: 'a[href*="details.php"]' #css选择器，选择带有 "href" 属性，并且值含有 "details.php" 的 "a" 元素
          attribute: title #从选中的元素提取 "title" 属性
```