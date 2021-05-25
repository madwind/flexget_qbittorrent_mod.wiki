## html_rss

从种子列表页构造下载数据，可自定义属性用于过滤种子，例如优惠、做种数、下载人数等等页面提供的一切属性。需要有css选择器知识。

使用前请确认站点允许此类行为

```yml
    html_rss:
      url: <url>
      user-agent: <user-agent>
      cookie: <cookie>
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
| url | string | 种子列表页url
| user-agent | string | user-agent
| cookie | string | cookie
| params | string | 以"&"开头时使用字符串拼接构造下载连接，否则使用urljoin|
| root_element_selector | string | css选择器，选中根列表元素，一般为tr
| fields | dict | 生成entry属性，其中 title 和 url 是必选项

例：

```yml
      fields:
        title: #生成 entry['title'] 属性
          element_selector: 'a[href*="details.php"]' #css选择器，选择带有 "href" 属性，并且值含有 "details.php" 的 "a" 元素
          attribute: title #从选中的元素提取 "title" 属性
```