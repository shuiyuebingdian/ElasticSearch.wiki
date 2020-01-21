
搜索请求主体中的query元素允许使用[Query DSL](https://www.elastic.co/guide/en/elasticsearch/reference/5.5/query-dsl.html)定义查询

    	GET /_search
	{
		"query" : {
			"term" : { "user" : "kimchy" }
		}
	}
