# 设置使用指北

其实没什么好说的，只有一个地方需要讲一下。那就是如何自定义搜索引擎：

通过观察地址栏的内容，你会发现里面有些文本就是你搜索的内容。

在这里比如我们使用百度搜索 asd，那么地址栏的地址就是 `https://www.baidu.com/s?wd=asd&rsv_spt=1&rsv_iqid=0xdb4e1d6b00092bf3&issp=1&f=8&rsv_bp=1&rsv_idx=2&ie=utf-8&tn=baiduhome_pg&rsv_dl=tb&rsv_enter=1&rsv_sug3=4&rsv_sug1=1&rsv_sug7=001&rsv_sug2=0&rsv_btype=i&inputT=287&rsv_sug4=1749&rsv_sug=9` 这么一大串

我们不关心其他的，我们只关心开头的这么一段：`https://www.baidu.com/s?wd=asd`

你会发现 asd 出现在了 `wd=` 后面

那么我们尝试把 asd 替换为 cvb 即 `https://www.baidu.com/s?wd=cvb`，并再次输入地址栏

你就会发现页面显示的是搜索 cvb 的结果

至此，得到一个结论：`https://www.baidu.com/s?wd=要搜索的内容`

而在此扩展内使用 `{}` 表示搜索的内容，即 `https://www.baidu.com/s?wd={}`

接下来把 `https://www.baidu.com/s?wd={}` 写进自定义搜索引擎的输入框内即可完成搜索引擎的自定义了。