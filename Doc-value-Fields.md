允许返回每个匹配项的字段的doc值表示形式

	GET /_search
	{
		"query" : {
			"match_all": {}
		},
		"docvalue_fields" : ["test1", "test2"]
	}
文档值字段可用于未存储的字段。

请注意，如果fields参数指定没有docvalues的字段，它将尝试从字段数据缓存中加载该值，从而将该字段的术语加载到内存中（缓存），这将导致更多的内存消耗。