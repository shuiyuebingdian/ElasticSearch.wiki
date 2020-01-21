使用from和size 参数可以分页结果。该from参数定义了要获取的第一个结果的偏移量。该size参数允许您配置要返回的最大匹配数。

虽然from和size可以被设置为请求参数，它们也可以在搜索正文内。from默认为0，size 默认为10。

	GET /_search
	{
		"from" : 0, "size" : 10,
		"query" : {
			"term" : { "user" : "kimchy" }
		}
	}
请注意，from+ size不能超过index.max_result_window 默认设置为10,000 的索引设置。有关 进行深度滚动的更有效方法，请参见[Scroll](https://www.elastic.co/guide/en/elasticsearch/reference/5.5/search-request-scroll.html)或[Search After](https://www.elastic.co/guide/en/elasticsearch/reference/5.5/search-request-search-after.html) API。