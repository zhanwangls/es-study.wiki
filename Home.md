[TOC]



## 背景

Lucene是基于java的全文检索类库，它只是一个工具包，不支持水平扩展。

互联网上的很多搜索引擎应用基本都是基于Lucene实现的，包括solr、elasticsearch。

elasticsearch具体高可用、可扩展的特性。

服务高可用：一台机器宕机了后，不影响提供服务

数据高可用：一台机器宕机了后，数据不会缺失

可扩展：增加一台机器后，数据可以同步到新的机器上

## 安装

* JVM配置建议：

  Xms和Xmx设置成一样

  Xmx不要超过机器内存的50%

  不要超过30GB  https://www.elastic.co/cn/blog/a-heap-of-trouble

## 概念

### 分片

主分片：创建之后不可以修改，除非reindex。number_of_shards。

副本分片：创建之后数量可以动态修改。number_of_replicas。

### 衡量相关性

Precision（查准率）：尽可能返回较少的无关文档

Recall（查全率）：尽可能返回较多的相关文档

Ranking：是否能按照相关度进行排序

可以通过es的查询和相关参数，改善搜索的Precision和Recall

### 相关性和相关性算分

打分的本质是排序，把最符合用户需求的分档排在最前面。ES5之前是TF-IDF，ES5之后是BM25。

1. TF：

   Term Frequency，词频。

   词频出现次数/文档总词数。

   TF(总)=TF(term1)+TF(term2)+TF(term3)+......

2. IDF：

   Inverse Document Frequency：逆文档频率。

   log(全部文档数/检索词出现过的文档数)

3. TF-IDF：

   本质上是将TF求和变成了加权求和：TF-IDF(总)=TF(1)\*IDF(1)+TF(2)\*IDF(2)+....

   IDF的概念最早是剑桥大学的"斯巴克琼斯"提出，但没有解释为什么用log函数，而不是其他函数。

   1970、1980年代萨尔顿和罗宾逊，进行了进一步的证明和研究，并用香农信息论做了证明。

   现代搜索引擎，是对TF-IDF进行大量的细微优化

4. BM25

   与经典TF-IDF相比，当TF无限增加时，BM25的算分会趋于一个数值。

5. Explain

   查看算分过程。

   ```
   GET /my-index/_search
   {
     "explain": true,
     "query" : {
       "match" : { "message" : "GET /search" }
     }
   }
   ```

6. 自定义算分

   ```
   PUT my_index
   {
     "settings": {
       "similarity":{
         "my_similarity":{
           "type":"BM25",
           "b":0,            // 默认0.75（取值范围0~1），0代表禁止Normalization
           "k1":2            // 默认1.2，数值越小，饱和度越高
         }
       }
     },
     "mappings": {
       "_doc":{
         "properties": {
           "field1":{
             "type":"text",
             "similarity":"my_similarity"
           }
         }
       }
     }
   }
   ```

7. boosting & boosting query

   是控制相关度的一种手段。

   可以放在索引、字段、查询子条件中。

   boost>1，打分的相关度相对性提升

   0<boost<1，打分的权重相对性降低

   boost<0，贡献负分

   ```
   POST my_index/_bulk
   {"index":{"_type":"_doc","_id":4}}
   {"title":"Apple","content":"Apple,Apple"}
   {"index":{"_type":"_doc","_id":5}}
   {"title":"Apple,Apple","content":"Apple"}
   
   // 字段打分
   GET my_index/_search
   {
     "query": {
       "bool": {
         "should": [
           {
             "term": {
               "title": {
                 "value": "apple",
                 "boost": 2
               }
             }
           },
           {
             "term": {
               "content": {
                 "value": "apple"
               }
             }
           }
         ]
       }
     }
   }
   
   POST my_index/_bulk
   {"index":{"_type":"_doc","_id":6}}
   {"title":"Apple Pie"}
   {"index":{"_type":"_doc","_id":7}}
   {"title":"Apple Mac"}
   
   // 对语句算分  "Apple Pie" 排到后面
   GET my_index/_search
   {
     "query": {
       "boosting": {                // boosting query 用于相关性算分
         "positive": {              // 加分
           "term": {
             "title": {
               "value": "apple"
             }
           }
         },
         "negative": {             // 减分
           "term": {
             "title": {
               "value": "pie"
             }
           }
         },
         "negative_boost": 0.2    // 减分权重
       }
     }
   }
   ```

8. 注意不同版本的es，算分算法略有不同，结果会有差异。

9. 监控并且理解用户行为

   将搜索结果提高到极高水平，唯一途径：

   > 需要具有度量用户行为的强大能力：不要过度调试相关度，而要监控搜索结果
   >
   > 可以在后台实现统计数据：如用户点击最顶端结果的频次

### 中文分词的演变

1. 最早是"字典法"，最容易想到的方法。（北京航空大学梁南元教授）

   一个句子从左到右扫一遍，遇到有的词就标示出来，找到复合词，就找最长的。

   不认识的字串就分割成单词。

2. 最小词数分词理论（哈工大王晓龙博士）

   一句话应该分成数量最少的词串。

   但不能解决二义性问题。

3. 统计语言模型（清华大学郭进博士）

   解决了二义性问题，将中文分词的错误率降低了一个量级。

   概率问题，动态规划+维特比算法快速找到最佳分词。

4. 基于统计的机器学习算法

   常用HMM、CRF、SVM、深度学习。

常见的分词器都是使用机器学习算法和词典相结合。一是提高准确率，二是改善领域适应性。

IK分词器：支持词典热更新

pinyin分词器

## API

### Document

#### index

`PUT my_index/_doc/1` 

id不存在时，创建文档；id存在时，删除原来文档，再新建文档，version增加

#### create

`PUT my_index/_create/1` id不存在时报错，等价于`PUT my_index/_doc/1?op_type=create`

`POST my_index/_doc` id自动生成

#### get

`GET my_index/_doc/1`

#### delete

`DELETE my_index/_doc/1`

#### update

```
POST my_index/_update/1
{
 "doc" : {
     "name" : "new_name"
 }
}
```

id必须存在，只会对指定的字段增改。

内容要加上doc这层。

默认情况下，没有变化的更新会被忽略掉，并且返回`"result": "noop"`

#### bulk

支持index、update、create、delete四种操作。

index、update、delete的参数在操作的下一行指定，delete没有参数。

每条操作都会返回结果，单条执行失败不会影响其他操作的运行。

```
POST _bulk
{ "index" : { "_index" : "test", "_id" : "1" } }
{ "field1" : "value1" }
{ "delete" : { "_index" : "test", "_id" : "2" } }
{ "create" : { "_index" : "test", "_id" : "3" } }
{ "field1" : "value3" }
{ "update" : {"_id" : "1", "_index" : "test"} }
{ "doc" : {"field2" : "value2"} }

POST /test/_bulk
{ "index" : { "_id" : "1" } }
{ "field1" : "value1" }
{ "delete" : { "_id" : "2" } }
{ "create" : { "_id" : "3" } }
{ "field1" : "value3" }
{ "update" : {"_id" : "1"} }
{ "doc" : {"field2" : "value2"} }
```

#### mget

```
GET /_mget
{
    "docs" : [
        {
            "_index" : "test",
            "_type" : "_doc",
            "_id" : "1"
        },
        {
            "_index" : "test",
            "_type" : "_doc",
            "_id" : "2"
        }
    ]
}
```

#### msearch

```
GET twitter/_msearch
{}                                                           // index 如果前面指定过，置为空
{"query" : {"match_all" : {}}, "from" : 0, "size" : 10}      // body
{}
{"query" : {"match_all" : {}}}
{"index" : "twitter2"}                                       // 重置index
{"query" : {"match_all" : {}}}
```

### Analyzer

分词器（Analyzer）

由三部分组成。

Character Filters：处理原始文本，如：去掉特殊字符。

Tokenizer：分词

Token Filer：加工切分后的词，如：删除停用词、增加同义词。

#### 测试分词API：_analyze

1. 用某个索引某个字段的分词器

```
GET my-index/_analyze
{
  "field": "field1",
  "text": ["我的国"]
}
```

2. 指定一个分词器

```
GET _analyze
{
  "analyzer": "ik_smart",
  "text": ["我的国"]
}
```

3. 自定义组合分词过程

```
GET _analyze
{
  "tokenizer": "standard",
  "text": ["<p>I&apos;m so <b>happy</b>!</p>"],
  "char_filter": ["html_strip"], 
  "filter": ["uppercase"]
}
或
GET _analyze
{
  "tokenizer": "keyword",
  "text": "<div>我的国-我的</div>",
  "char_filter": [
    {
      "type":"mapping",
      "mappings":["- => _"]
    },
    {
      "type":"html_strip"
    }
  ]
}
```

#### 自定义分词器

```
PUT my_index
{
  "settings": {
    "analysis": {
      "analyzer": {
        "my_custom_analyzer":{
          "type":"custom",                     // 设为custom代表自定义的
          "tokenizer":"my_tokenizer",
          "char_filter":["my_char_filter"],
          "filter":["lowercase","my_filter"]
        }
      },
      "char_filter": {
        "my_char_filter":{
          "type":"mapping",
          "mappings":[
            ":) => _happy_",
            ":( => _sad_"
            ]
        }
      },
      "tokenizer": {
        "my_tokenizer":{
          "type":"pattern",
          "pattern":" .,!?"
        }
      },
      "filter": {
        "my_filter":{
          "type":"stop",
          "stopwords": "_english_"
        }
      }
    }
  }
}
```



### Search

#### 语法：

```
/_search                             集群上所有的索引
/index1/_search                      
/index1,index2/_search
/index*/_search                      以index开头的索引
```

#### 两种查询方式

1. uri search

   `GET my_index/_search?q=query string syntax&from=xx&size=xx&...`   

   query string syntax是KV键值对，遵循query DSL的Query String Syntax语法。

2. request body search

   支持GET、POST，遵循query DSL语法，search body包括在"query"属性值中。
   
   ```
   GET my_index/_search
   {
   	"query":{
   		"match_all":{}
   	}
   }
   ```

#### Profile

debug工具，查看查询如何被执行。

```
GET /my-index/_search
{
  "profile": true,
  "query" : {
    "match" : { "message" : "GET /search" }
  }
}
```

#### Query String Syntax

1. 指定字段

   `GET my-index/_search?q=field1:value1` 等价于`GET my-index/_search?q=value1&df=filed1`  TermQuery

2. 泛查询

   `GET my-index/_search?q=value1`  DisjunctionMaxQuery

3. 短语

   `GET my-index/_search?q=field1:"Beautiful Mind"`   Phrase Query

   查出field1包含Beautiful AND Mind的文档，区分先后顺序。

4. 分组

   `GET my-index/_search?q=field1:(Beautiful Mind)`  Boolean Query -> Term Query

   查出field1包含Beautiful OR field1包含Mind的文档  

5. 组合操作

   `GET my-index/_search?q=field1:Beautiful Mind`  Boolean Query -> Term Query + DisjunctionMaxQuery

   查出field1包含Beautiful  OR 所有字段包含Mind的文档

6. 布尔操作

   支持的操作符：

   AND、OR、NOT（必须大写），也可以写成&&、||、！

   +：must    -：must not

   `GET my-index/_search?q=field1:(quick brown +fox -news)`

   等价于

   `GET my-index/_search?q=field1:(quick brown AND fox NOT news)`

   等价于

   ```
   GET my-index/_search
   {
       "query": {
         "bool": {
           "must":     { "match":{"field1": "value1"  }  },
           "should":   { "match":{"field1": "value 1" }  },
           "must_not": { "match":{"field1": "value2"  }  }
       	}
       }
   }
   ```

7. 范围查询

   用于查询日期、数字、字符串

   用区间表示，[]闭区间，{}开区间，中间用TO连接

   `GET my-index/search?q=field1:[1,*]`

8. 算术符号

   `GETmy-index/_search?q=filed1:>=1992`

9. 通配符查询

   ？：代表一个   *：代表0或多个

   `GET my-index/_search?q=field1:mi?d`

10. 正则查询

    `GET my-index/_search?q=field1:[bt]oy`

11. 模糊匹配

    使用符号：~，后接相差个数，针对term

    `GET my-index/_search?q=field1:befutiful~1`

12. 近似查询

    针对phrase

    `GET my-index/_search?q=field1:"lord rings"~2`

    可以搜到"lord of the rings"

#### request body search

string query syntax作用有限，很多高级功能，只有在request body才能实现。

1. 分页

   ```
   GET my-index/_search
   {
   	"from":0,         // 起始值0
   	"size":"10",      // 默认返回10个
   	"query":{
   		"match_all":{}
   	}
   }
   ```

2. 排序

   ```
   GET my-index/_search
   {
   	"sort":[{"order_date":"desc"}],
   	"from":0,       
   	"size":"10",     
   	"query":{
   		"match_all":{}
   	}
   }
   ```

3. _source filtering

   有的文档过大，可以只返回想要的字段

   ```
   GET my-index/_search
   {
   	"_source":["order_date"],       // 支持通配符
   	"from":0,        
   	"size":"10",    
   	"query":{
   		"match_all":{}
   	}
   }
   ```

4. 脚本字段

   使用painless脚本语言。

   什么时候可以使用脚本字段？

   比如当需要用不同的汇率算出不同的价格，作为一个值返回的时候。

   ```
   GET my-index/_search
   {
     "script_fields": {
       "new_field": {                                        // 脚本字段名字
         "script": {
           "lang": "painless",
           "source":"doc['field1.keyword'].value+'_hello'"    // .value是painless的语法
         }
       },
       "test_field":{
         "script":{
           "lang": "painless",
           "source":"doc['field1.keyword'].value+'_word'"
         }
       }
     }, 
     "query": {
       "match_all": {}
     }
   }
   
   Response：
   {
   	......
     "hits": {
       "total": 1,
       "max_score": 1,
       "hits": [
         {
           "_index": "my-index",
           "_type": "_doc",
           "_id": "5",
           "_score": 1,
           "fields": {                              // 返回结果用"fields"字段包裹。
             "new_field": [
               "value 1 beautiful_hello"
             ],
             "test_field": [
               "[value 1 beautiful]_word"
             ]
           }
         }
       ]
     }
   }
   ```

5. 查询表达式：Match

   ```
   GET my-index/_search
   {
   	"query":{
   		"match":{
   			"field1":"Last Christmas"     // field1字段包含Last OR field1字段包含Christmas
   		}
   	}
   }
   等价于
   GET my-index/_search
   {
   	"query":{
   		"match":{
   			"field1":{
   				"query":"Last Christmas",
   				"operator":"OR"
   			}
   		}
   	}
   }
   等价于
   GET my-index/_search?q=field1:(Last Christmas)
   ```

6. 查询表达式：Match Phrase

   ```
   GET my-index/_search
   {
   	"query":{
   		"match_phrase":{
   			"field1":{
   				"query":"Last Christmas",    // 作为一个短语，单词之间有先后顺序
   				"slot":1                     // 近似查询，中间可以间隔一个单词
   			}
   		}
   	}
   }
   等价于
   GET my-index/_search?q=field1:"Last Christman"~1
   ```

7. 查询表达式：query string

  类似于uri string
  
  ```
  GET my-index/_search
  {
  	"query":{
  		"query_string":{
  			"fields":["field1"],
  			"query":"Last AND Christmas"
  		}
  	}
  }
  等价于
  GET my-index/_search?q=field1:(Last AND Christmas)
  ```

8. 查询表达式：simple query string

   类似query string，会忽略错误的语法，只支持部分查询语法。

   不支持AND、OR、NOT，会当做字符串处理，通过指定default_operator的方式进行操作，Term之间默认关系是OR。

   支持：+替代AND、-替代NOT、|替代OR

   ```
   GET my-index/_search
   {
   	"query":{
   		"simple_query_string":{
   			"query":"Last AND Christmas",
   			"fields":["field1"],
   			"default_operator":"AND"
   		}
   	}
   }
   ```

#### 基于Term的查询

es不会对要搜索的term进行分词，会将它作为整体在倒排索引中精确匹配。

Term查询也会算分。

Term level Query：Term Query、Range Query、Exists Query、Prefix Query、Wildcard Query

````
POST my_index/_bulk
{"index":{"_id":1}}
{"productID":"XHDK-A-1293-#f33","desc":"iPhone"}

GET my_index/_search
{
	"query":{
		"term":{
			"desc":{
				"value":"iPhone"      // 不会搜到结果，desc创建索引的时候会分词，变成iphone
			}
		}
	}
}

GET my_index/_search
{
	"query":{
		"term":{
			"desc":{
				"productID":"xhdk"      // 不会搜到结果
			}
		}
	}
}

GET my_index/_search
{
	"query":{
		"term":{
			"desc":{
				"productID.keyword":"XHDK-A-1293-#f33" // productID被索引后分成了xhdk、a、1293、#f33的词项，keyword会保存原文本
			}
		}
	}
}
````

使用constant_score转为filter，避免算分，节省开销；同时Filter也可以利用缓存。

```
GET my_index/_search
{
  "query": {
    "constant_score": {              // _score会变成一个固定的值
      "filter": {
        "term": {
          "productID.keyword": "XHDK-A-1293-#f33"
        }
      },
      "boost": 1.2             // 修改_score，默认返回_score=1.0
    }
  }
}
```

#### 基于全文本的查询

Text level Query：Match Query、Match Phrase Query、Query String Query

会对被搜索的内容进行分词算分处理。

#### 结构化数据查询

日期、布尔、数字是结构化的。

文本也可以是结构化的。如：铅笔的颜色集合，红、绿、蓝。

结构化文本有精确的格式，我们可以对这些格式进行逻辑操作。如比较范围、判断大小。

结构化文本可以使用：Term查询、Prefix前缀查询。

可以根据场景需要，决定是否算分。

```
// 布尔类型查询
GET my_index/_search
{
	"query":{
		"term":{
			"my_field":{
				"value":true
			}
		}
	}
}
// 数字range查询
GET my_index/_search
{
	"query":{
		"range":{
			"my_field":{
				"gte":20,
				"lte":10
			}
		}
	}
}
// 日期range查询
GET my_index/_search
{
	"query":{
		"range":{
			"my_field":{
				"gte":"now-1y"
			}
		}
	}
}
// exist查询
GET my_index/_search
{
	"query":{
	  "exists":{
	    "field":"my_field_name"
	  }
	}
}
// 多值字段的处理  查找该字段中包含该term项，不是等于
GET my_index/_search
{
	"query":{
	  "term": {
	    "tag.keyword": {
	      "value": "tag1"   // ["tag1,tag2"]也会被查出来
	    }
	  }
	}
}
```

#### bool Query

复合查询。支持一个或者多个查询条件组合。

相关性并不是全文检索的专利，也适用与yes|no子句，匹配的子句越多，相关性评分越高。如果多条查询子句被合并为一条复合查询语句，则每个查询子句计算得出的评分会被合并到总的相关性评分中。

bool查询支持嵌套，子查询不分前后顺序。

1. 共有四个子句：

   must：必须匹配，贡献算分。

   should：选择性匹配，贡献算分。

   must not：必须不匹配，属于filter context，不贡献算分。

   filter：必须匹配，属于filter context，不贡献算分。

   ```
   POST _search
   {
     "query": {
       "bool" : {
         "must" : {
           "term" : { "user" : "kimchy" }
         },
         "filter": {
           "term" : { "tag" : "tech" }
         },
         "must_not" : {
           "range" : {
             "age" : { "gte" : 10, "lte" : 20 }
           }
         },
         "should" : [
           { "term" : { "tag" : "wow" } },
           { "term" : { "tag" : "elasticsearch" } }
         ],
         "minimum_should_match" : 1, 
         "boost" : 1.0
       }
     }
   }
   ```

2. minimum_should_match的解释：

   只能紧跟在should后面。

   默认不传minimum_should_match时，当bool处在query上下文中时，如果must或者filter匹配了doc，那么should即便一条都不满足也可以召回doc；当bool处在父bool的filter上下文中时 或者 bool处在query上下文且没有must/filter子句的时候，should至少匹配1个才能召回doc。

   ```
   // 举例 where a=1 and (b=2 or c=3)
   // 方式1 minimum_should_match
   GET my_index/_search
   {
     "query": {
       "bool": {
         "filter": {
           "term": {
             "a": 1
           }
         },
         "should": [
           {
             "term": {
               "b": 2
             }
           },
           {
             "term": {
               "c": 3
             }
           }
         ],
         "minimum_should_match": 1
       }
     }
   } 
   // 方式2 嵌套  更直观，符合语义
   GET my_index/_search
   {
    "query": {
      "bool": {
        "filter": [
          {
            "term":{
              "a":1
             }
          },
          {
            "bool":{
              "should":[
                {
                  "term":{
                    "b":2
                  }
                },
                {
                  "term":{
                    "c":3
                  }
                }
             ]
            }
          }
        ]
      }
    } 
   } 
   
   ```

3. 查询语句的结构，会对相关度算分产生影响

   同一层级下的竞争字段，具有相同的权重。通过嵌套bool查询，可以改变对算分的影响。

4. should的算分过程

   加和should中两个查询的评分。

   乘以匹配语句的总数。

   除以所有语句的总数。

   should中的子句是竞争关系。

#### Dis Max Query

单字符串多字段查询。

返回其中任一查询中最高评分作为最终评分返回（Best Fields）。

```
POST my_index/_bulk
{"index":{"_id":1}}
{"title":"quick brown rabbits","body":"brown rabbits are commonly seen"}
{"index":{"_id":2}}
{"title":"keeping pets healthy","body":"my quick brown fox eats rabbits on a regular bases"}

// doc2排在doc1前面，如果是should查询，doc1排在doc2前面
GET my_index/_search
{
  "query": {
    "dis_max": {
      "tie_breaker": 0.7,
      "queries": [
        {
          "match": {
            "title": "brown fox"
          }
        },
        {
          "match": {
            "body": "brown fox"
          }
        }
      ]
    }
  }
}
```

1. tie_breaker参数：

   获得最佳匹配语句的评分_score。

   对其他语句的评分与tie_breaker相乘。

   对以上评分求和。

   tie_breaker取值[0,1]，0代表使用最佳匹配，1代表所有语句同样重要。

#### Multi Match Query

但字符串多字段查询。

1. best_fields(默认)

   ```
   GET my_index/_search
   {
     "query": {
       "multi_match": {
         "type": "best_fields", 
         "query": "brown fox",
         "fields": ["title","body"],
         "tie_breaker": 0.7,
         "minimum_should_match":"20%"
       }
     }
   }
   ```

2. most_fields

   匹配字段越多越好。

   将多个字段的算分累计叠加。

   同时可以使用boost值控制权重。

   ```
   PUT my_index
   {
     "mappings": {
       "properties": {
         "title":{
           "type": "text",
           "analyzer": "english"   // 英文分词器会提取词干，barks->bark，barking->bark
         }
       }
     }
   }
   
   POST my_index/_bulk
   {"index":{"_id":1}}
   {"title":"My dog barks"}
   {"index":{"_id":2}}
   {"title":"I see a lot of barking dogs on the road"}
   
   // doc1排在doc2前面，因为分词后都有 bark、dog，但是doc1语句更短
   GET my_index/_search
   {
     "query": {
       "match": {
         "title": "barking dogs"
       }
     }
   }
   ```

   按照语义，barking dogs应该doc2更符合，可以通过添加子字段来解决，提升召回率。

   ```
   PUT my_index
   {
     "mappings": {
       "properties": {
         "title":{
           "type": "text",
           "analyzer": "english",
           "fields": {
             "std":{
               "type":"text",
               "analyzer":"standard"
             }
           }
         }
       }
     }
   }
   
   POST my_index/_bulk
   {"index":{"_id":1}}
   {"title":"My dog barks"}
   {"index":{"_id":2}}
   {"title":"I see a lot of barking dogs on the road"}
   
   // doc2排在doc1前面
   GET my_index/_search
   {
     "query": {
       "multi_match": {
         "type": "most_fields", 
         "query": "barking dogs",
         "fields": ["title^10","title.std"]   // ^10 增加title的权重
       }
     }
   }
   ```

   

3. cross_fields

   需要在多个字段中确定信息，单个字段只能作为整体的一部分，希望在任何这些列出的字段中找到尽可能多的词。

   支持operator、boost权重。

   copy_to也可以实现相同功能，但是需要额外的存储空间，并且不能控制单个字段权重。

   ```
   PUT my_index/_create/1
   {
     "street":"5 Poland Street",
     "city":"London",
     "county":"United Kingdom",
     "postcode":"W1V 3DG"
   }
   
   GET my_index/_search
   {
     "query": {
       "multi_match": {
         "type": "cross_fields", 
         "query": "Poland Street W1V",
         "operator": "and", 
         "fields": ["street","city","county","postcode"]
       }
     }
   }
   ```

#### Function Score Query

可以在查询结束后，对每一个匹配的文档进行一系列的重新算分，根据新生成的分数进行排序。

```
PUT my_index/_bulk
{"index":{"_id":1}}
{"polular":100,"title":"Pet Rabbits"}
{"index":{"_id":2}}
{"polular":10,"title":"Pet Dog"}
```

**参数**

max_boost：限制最高得分，多于该得分的文档的得分会被设为max_boost的值。

min_score：限制最低得分，少于该得分的文档会被剔除。

boost_mode：相关性算分与函数分的计算方式。multiply(default)、replace、sum、ave、max、min

score_mode：多个函数分之间的计算方式，每个文档都会被定义的functions计算。multiply(default)、sum、avg、first、max、min

```
// Max(polular*1.2*weight,_score)
GET my_index/_search
{
  "query": {
    "function_score": {
      "query": {
        "match": {
          "title": "pet dog"
        }
      },
      "functions": [
        {
          "field_value_factor": {
            "field": "polular",
            "factor": 1.2,
            "modifier": "none",
            "missing":1
          }
        },
        {
          "weight": 2
        }
      ],
      "score_mode": "multiply",
      "boost_mode": "max",
      "max_boost": 200,
      "min_score": 30
    }
  }
}
```

**function score**

可以使用filter过滤搜索结果，只给过滤后的结果应用functions。

```
GET /_search
{
    "query": {
        "function_score": {
          "query": { "match_all": {} },
          "boost": "5",                 // Boost for the whole query
          "functions": [
              {
                  "filter": { "match": { "test": "bar" } },
                  "random_score": {},      // function score
                  "weight": 23
              },
              {
                  "filter": { "match": { "test": "cat" } },
                  "weight": 42            // function score
              }
          ],
          "max_boost": 42,
          "score_mode": "max",
          "boost_mode": "multiply",
          "min_score" : 42
        }
    }
}
```

1. weight：为每个文档设置一个简单而不被规范化的权重。

   值是float类型，会将相关性算分与weight值相乘

   ```
   GET my_index/_search
   {
     "query": {
       "function_score": {
         "query": {
           "match": {
             "title": "pet dog"
           }
         },
         "functions": [
           {"weight": 3}
         ]
       }
     }
   }
   ```

2. random_score：

   适用于为每一个用户使用一个不同的随机算分结果。不同用户的结果是随机的，但用一个用户每次搜索的结果固定不变。

   field：与相关性算分相运算的字段

   seed：种子，只要种子不变，相同的文档和搜索语句就会搜出相同的结果

   ```
   GET my_index/_search
   {
     "query": {
       "function_score": {
         "query": {
           "match": {
             "title": "pet dog"
           }
         },
         "functions": [
           {
             "random_score": {
               "field":"polular",
               "seed": 314159265358
             }
           }
         ]
       }
     }
   }
   ```

3. field_value_factor：

   使用该字段的数值，来修改_score，例如将"热度"作为算分参考因素

   field：与相关性算分相运算的字段

   factor：权重，defaults to 1，与field字段相乘

   modifier：平滑函数

   missing：如果没有该field，则相关性算分与missing的值相乘，相当于一个默认值。

   ```
   // _score*(polular*1.2)
   GET my_index/_search
   {
     "query": {
       "function_score": {
         "query": {
           "match": {
             "title": "pet dog"
           }
         },
         "functions": [
           {
             "field_value_factor": {
               "field": "polular",
               "factor": 1.2,
               "modifier": "none",
               "missing":1
             }
           }
         ]
       }
     }
   }
   ```

4. script_score：自定义脚本，完全控制所需逻辑。

5. decay functions：衰减函数。以某个字段的值为准，距离某个值越近，得分越高。

#### Search Template

作用：解耦程序，定义一个搜索契约，开发人员/搜索工程师/性能工程师 各司其职。

创建模板

```
POST _scripts/<templateid>
{
  "script":{
    "lang":"mustache",
    "source":{
      "query":{
        "query": {
          "multi_match": {
            "type": "cross_fields", 
            "query": "{{query_string}}",
            "operator": "and", 
            "fields": ["street","city","county","postcode"]
          }
        }
      }
    }
  }
}
```

查看模板

```
GET _scripts/<templateid>
```

使用模板进行搜索

```
GET [my_index]/_search/template
{
  "id":"<templateid>",
  "params": {
    "query_string":"Poland Street W1V"
  }
}
```

调试模板

```
GET _render/template
{
  "source": "{ \"query\": { \"terms\": {{#toJson}}statuses{{/toJson}} }}",
  "params": {
    "statuses" : {
        "status": [ "pending", "published" ]
    }
  }
}
```

#### Index Alias

作用：可以实现零停机运维

操作别名

```
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "my_index",
        "alias": "yu"
      }
    }
  ]
}
```

filtered aliases：

会对相同的索引创建不同的views。通过别名可以查到该view中的数据。

```
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "my_index",
        "alias": "yu2",
        "filter": {
          "match": {
            "name": "Ruyu"
          }
        }
      }
    }
  ]
}
```

#### suggest

将输入的文本分解为token，然后再索引的字典里查找相似的term返回。

```
POST my_index/_bulk
{"index":{"_id":1}}
{"body":"lucene is very cool"}
{"index":{"_id":2}}
{"body":"Elasticsearch builds on top of lucene"}
{"index":{"_id":3}}
{"body":"Elacticsearch rocks"}
{"index":{"_id":4}}
{"body":"elastic is the company behind ELK stack"}
{"index":{"_id":5}}
{"body":"Elk stack rocks"}
{"index":{"_id":6}}
{"body":"elasticsearch is rock solid"}
```

精准度：completion>phrase>term

召回率：term>phrase>completion

性能：completion>phrase>term

1. term suggester

   ```
   // lucen推荐lucene，rock没有推荐
   GET my_index/_search
   {
     "query": {
       "match": {
         "body": "lucen rock"
       }
     },
     "suggest": {
       "my_suggest": {
         "text": "lucen rock",
         "term": {
           "field": "body",
           "suggest_mode":"missing",
         }
       }
     }
   }
   
   // lucen推荐lucene，hocks推荐rocks
   GET my_index/_search
   {
     "query": {
       "match": {
         "body": "lucen rock"
       }
     },
     "suggest": {
       "my_suggest": {
         "text": "lucen hocks",
         "term": {
           "field": "body",
           "suggest_mode":"always",
           "prefix_length":0,
           "sort":"frequency"
         }
       }
     }
   }
   ```

   > suggest_mode有以下几种类型
   >
   > missing：如索引中已存在就不提供建议。（default）
   >
   > popular：即使索引中存在，也会推荐出现频率更加高的词。
   >
   > always：无论索引中是否存在，都提供建议。

   > 每个建议都包含了一个算分，相似性是通过Levenshtein Edit Distance的算法实现的。核心思想就是一个词改动多少字段就可以和另外一个词一致。提供了很多可选参数来控制相似性的模糊程度。如：max_edits

2. phrase suggester

   ```
   GET my_index/_search
   {
     "suggest": {
       "my_suggest": {
         "text": "lucne and elasticsear rock",
         "phrase":{
           "field":"body",
           "max_errors":2,
           "confidence":0
         }
       }
     }
   }
   ```

   > max_errors：最多可以拼错的term数
   >
   > confidence：限制返回结果数，默认为1

3. complete suggester

   自动补全。用户每输入一个字符，就需要即时发送一个查询请求查找匹配项。

   对性能要求比较苛刻，es采用了不同的数据结构，并非通过倒排索引完成。而是将analyze的数据编码成FST和索引一起存放。FST会被es这个加载进内存，速度很快。

   FST只能用于前缀查找。

   ```
   // 先定义mapper的type
   PUT my_index
   {
     "mappings": {
       "properties": {
         "title_completion":{
           "type": "comletion"
         }
       }
     }
   }
   // 返回以e开头的文档
   GET my_index/_search
   {
     "suggest": {
       "my_suggest": {
         "prefix":"e",
         "completion":{
           "field":"title_completion"
         }
       }
     }
   }
   ```

4. context suggester

   complete suggester的扩展，可以在搜索中加入更多上下文信息。

   如在咖啡栏目，搜索"star"，startbucks排在前面。在电影栏目，搜索"star"，star war排在前面。

   > 可以定义两种类型的context：
   >
   > category：任意字符串
   >
   > geo：地理位置信息

   ```
   // 首先定义mapping，还是completion类型，同时增加contexts
   PUT my_index
   {
     "mappings": {
       "properties": {
         "comment_autocomplete":{
           "type": "completion",
           "contexts":[{
             "type":"category",
             "name":"comment_category"
           }]
         }
       }
     }
   }
   
   // 索引数据，并为每个文档加入context信息
   POST my_index/_doc/1
   {
     "comment":"I love the star war movies",
     "comment_autocomplete":{
       "input":["star wars"],
       "contexts":{
         "comment_category":"movies" 
       }
     }
   }
   POST my_index/_doc/2
   {
     "comment":"Where can I find a Starbucks",
     "comment_autocomplete":{
       "input":["starbucks"],
       "contexts":{
         "comment_category":"coffee" 
       }
     }
   }
   
   // 搜索到doc2
   GET my_index/_search
   {
     "suggest": {
       "my_suggest": {
         "prefix":"star",
         "completion":{
           "field":"comment_autocomplete",
           "contexts":{
             "comment_category":"coffee" 
           }
         }
       }
     }
   }
   ```

#### 跨集群搜索

首先设置集群级别的mapping

```
PUT _cluster/settings
{
  "persistent": {
    "cluster": {
      "remote": {
        "cluster_one": {
          "seeds": [
            "127.0.0.1:9300"
          ]
        },
        "cluster_two": {
          "seeds": [
            "127.0.0.1:9301"
          ]
        },
        "cluster_three": {
          "seeds": [
            "127.0.0.1:9302"
          ],
          "skip_unavailable":true    // 跳过不可用的集群
        }
      }
    }
  }
}
```

搜索

```
GET /twitter,cluster_one:twitter,cluster_two:twitter/_search
{
  "query": {
    "match": {
      "user": "kimchy"
    }
  }
}
```







### Mapping

#### 数据类型

简单类型：Text/Keyword、Date、Integer/Floating、Boolean、IPv4/IPv6

复杂类型：对象类型/嵌套类型

特殊类型：geo_point&geo_shape/percolator

**Exact Values v.s Full Text**

Exact Values：精确数值，包括数字/日期/具体一个字符串（eg:"Apply Store"）——keyword，在索引时，不需要做分词处理

Full Text：全文本，非结构化的文本数据——text，索引会做分词处理

#### Dynamic Mapping

写入文档时，如果索引不存在，则会自动创建索引，es会根据文档信息，推算出字段的类型。但有时可能推算不准确，比如：地理位置信息。

mapping默认支持dynamic。

| JSON类型 | es字段映射                                                   |
| -------- | ------------------------------------------------------------ |
| 字符串   | 1. 如果是日期格式，映射为Date。2. 如果是数字，映射为数字字符串。但是可以通过配置设置自动映射成Float或Long 3. 如果是文本字符串，映射为Text，并增加Keyword字段。 |
| 布尔值   | boolean                                                      |
| 浮点数   | float                                                        |
| 整数     | long                                                         |
| 对象     | object                                                       |
| 数组     | 由第一个非空数值的类型所决定                                 |
| 空值     | 忽略                                                         |

 ```
PUT my_index/_doc/1
{
  "date":"2021-02-18",           // date
  "isAdmin":true,                // boolean
  "isUser":"true",               // text + keyword
  "age":29,                      // long
  "height":159.5,                // float
  "address":null,                // 不映射字段
  "habit":["swim","fitness"],    // test + keyword
  "child":{                      // 
    "age":1
  }
}
 ```

dynamic设置：

```
 PUT my_index/_mapping/_doc   // PUT API可以更新dynamic设置
 {
   "dynamic":false
 }
```

#### 更改Mapping字段类型

1. 新增加字段

   1.1 如果Dynamic设为true，有新增字段的文档写入，mapping就会更新

   1.2 如果Dynamic设为false，mapping不会更新，新增字段无法被索引，但是会存储在_source中

   1.3 如果Dynamic设为strict，文档写入失败

2. 更改已有字段

   一旦有数据写入，es不支持修改字段定义。

   因为Luence实现的倒排索引，一旦生成就不允许修改。

   需要修改已有字段的类型，需要reindex。

#### 显式定义Mapping

创建索引时，指定mapping

```
PUT my_index
{
	"mappings":{
		"properties":{
			"field1":{
				"type":"text"
			}
		}
	}
}
```

#### Mapping的一些参数

1. index

   默认：true

   false时，字段不会创建倒排索引，节省磁盘开销。

2. index_options

   控制倒排索引记录的内容。

   docs：记录doc id   (Text之外类型的默认值)

   freqs：doc id / term frequencies 

   positions：doc id / term frequencies / term position   (Text类型默认值)

   offsets：doc id / term frequencies / term position / charactor offsets （可以提供高亮提示的性能）

   记录内容越多，占用空间越大

3. null_value

   NULL值不会被索引和搜索。

   null_value将NULL值，指定为一个需要的String值，可以实现对NULL值搜索。

   只有keyword类型支持null_value

4. copy_to

   _all在7中被copy_to所取代。

   copy_to将字段的数值拷贝到目标字段。可以用目标字段查询。

   copy_to的目标字段不出现在搜索结果的_source中。

5. 数组类型

   es不提供专门的数组类型，但是任何字段，都可以包含多个相同类型的数值。

   ```
   PUT my_index
   {
     "mappings": {
       "_doc":{
         "properties":{
           "field1":{
             "type":"text",
             "index":false
           },
           "field2":{
             "type":"text",
             "index_options":"offsets"
           },
           "field3":{
             "type":"keyword",
             "null_value":"NULL"
           },
           "field4":{
             "type":"text",
             "copy_to":"full_name"
           },
           "field5":{
             "type":"text",
             "copy_to":"full_name"
           },
           "field6":{
             "type":"long"
           },
           "full_name":{      // 如果这里不显示定义，创建文档的时候，会自动创建，但是dynamic:false会报错
             "type":"text"    // 如果该字段创建文档时，设了值，同时copy_to字段也设了值,则搜索时两个值都会起作用。个人猜测，类似于该字段包含了多种相同类型的数值
           }
         }
       }
     }
   }
   ```

   ```
   //-----测试copy_to、数组
   PUT my_index/_doc/1
   {
     "field1":"value1",
     "field2":"value2",
     "field3":null,
     "field4":"Sun",
     "field5":"Ruyu",
     "field6":[1,5,10]
   }
   PUT my_index/_doc/2
   {
     "field1":"value1",
     "field2":"value2",
     "field3":null,
     "field4":"Sun",
     "field5":"Ruyu",
     "field6":[1,5,10],
     "full_name":"test"
   }
   PUT my_index/_doc/3
   {
     "field1":"value1",
     "field2":"value2",
     "field3":null,
     "field6":[5,10],
     "full_name":"test"
   }
   GET my_index/_search?q=full_name:Sun     // doc:1、2
   GET my_index/_search?q=full_name:test     // doc:2、3
   GET my_index/_search?q=field6:1          // doc:1、2
   ```

6. 多字段类型

   可以为字段增加子字段。

   为相同字段的不同用途提供不同字段定义

   ```
   PUT my_index
   {
   	"mappings":{
   		"_doc":{
   			"properties":{
   				"my_field_name":{
   					"type":"text",
   					"fields":{
   						"keyword_field":{
   							"type":"keyword",
   							"ignore_above":256
   						}
   					}
   				}
   			}
   		}
   	}
   }
   ```

7. Norms

   不需要算分，norms设为false。

#### Dynamic Templates

match conditions：

match_mapping_type：作用于数据类型

match、unmatch：作用于字段名，支持表达式

match_pattern：支持正则，与match相同，作用于字段名

path_match、path_unmatch：作用于多级结构，用"."分隔路径

```
PUT my_index
{
  "mappings": {
    "_doc":{
      "dynamic_templates": [
        {
          "full_name": {                   // my_template_name
            "path_match":   "name.*",      // match conditions
            "path_unmatch": "*.middle",
            "mapping": {                   // mapping
              "type":       "text",
              "copy_to":    "full_name"
            }
          }
        }
      ]
    }
  }
}
```



### Index Templates

新建的索引按照模板创建mapping和setting。

模板创建顺序：

先按照es默认的mappings、settings。

依次应用order值低到高的设定，后面的会覆盖前面的设定。

如果创建索引时，指定了mappings、settings，应用索引的设定。

```
PUT _template/my_template
{
	"order":0,
  "index_patterns":["my_*"],
  "mappings": {
    "numeric_detection":"true",  // dynamic mapping，数字字符串映射为long
    "date_detection":false  // dynamic mapping，日志字符串映射为text，不映射为date
  },
  "settings": {
   "number_of_shards": 1
  }
}
```

### 聚合

aggregation语法：

建议使用聚合时，size设为0。

```
"aggs" : {                                       // 和query同级
    "<aggregation_name>" : {                     // 自定义名称
        "<aggregation_type>" : {                 // 聚合的定义 type+body
            <aggregation_body>
        }
        [,"meta" : {  [<meta_data_body>] } ]?
        [,"aggs" : { [<sub_aggregation>]+ } ]?   // 子聚合查询
    }
    [,"<aggregation_name_2>" : { ... } ]*        // 多个同级的查询
}
```

#### Bucket Aggregation

返回一系列满足条件的文档集合，分桶。类似mysql的group。

常用的有：

1. Terms：根据keyword分类。如给某个商品打了"高、中、低"档标签。text类型如果要做term aggregation，需要将field data打开，先对内容做分词处理，再根据分词后的term聚合。keyword默认支持doc_value。

2. 数字类型：Range、Data Range、Histogram(直方图)、Date Histogram

3. 支持嵌套：分桶中再做分桶，子聚合可以是bucket，也可以是metric。

```
// 这里的user字段是keyword类型
// term
GET kibana_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "user_agg": {
      "terms": {
        "field": "user",
        "size": 100                        // 默认只返回10个桶
      }
    }
  }
}

// cardinality
GET kibana_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "user_count": {
      "cardinality": {
        "field": "user"
      }
    }
  }
}

// 嵌套分桶   获取前10个不同用户的前3个价格最高的文档
GET kibana_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "user_agg": {
      "terms": {
        "field": "user",
        "size": 10
      },
      "aggs": {
        "top_price": {
          "top_hits": {
            "size": 3,
            "sort": [
                {"taxful_total_price":{"order":"desc"}}
              ]
          }
        }
      }
    }
  }
}

// range  
GET kibana_sample_data_ecommerce/_search?size=0
{
  "aggs": {
    "price_range": {
      "range": {
        "field": "taxful_total_price",
        "ranges": [
          {
            "to": 100
          },
          {
            "from":100,                              // from是闭区间
            "to": 500                                // to是开区间
          },
          {
            "key": "大于500",                         // 自定义每个分桶名称，默认会生成一个值
            "from":500
          }
        ]
      }
    }
  }
}

// histogram
GET kibana_sample_data_ecommerce/_search?size=0
{
  "aggs": {
    "price_histogram":{
      "histogram": {
        "field": "taxful_total_price",
        "interval": 50,                   
        "extended_bounds": {                     //边界限定，相当于一个补全的作用，不是过滤的作用
          "min": 0,                              //min>最小值，去最小值；max<最大值，去最大值
          "max": 5000                            //只有min_doc_count=0才起作用
        },
        //"min_doc_count": 1                     //小于这个值的bucket不会显示出来
      }
    }
  }
}
```

增加terms聚合速度：可以通过开启预加载的方式，默认是懒加载。专业为terms聚合的keyword字段使用。

会在在创建索引的时候，refresh阶段放到内存中。

```console
PUT my_index/_mapping
{
  "properties": {
    "tags": {
      "type": "keyword",
      "eager_global_ordinals": true
    }
  }
}
```

#### Metric Aggregation

数学运算，如：最大最小值。类似mysql的count等function。

可以分为两大类：

单值分析，只输出一个结果：min、max、avg、sum、cardinality(类似distinct count)

多值分析，输出多个分析结果：stats、extended stats、percentile、percentile rank、top hits

```
// min  max  avg
GET kibana_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "min_price": {
      "min": {
        "field": "taxful_total_price"
      }
    },
    "max_price": {
      "max": {
        "field": "taxful_total_price"
      }
    },
    "avg_price": {
      "avg": {
        "field": "taxful_total_price"
      }
    }
  }
}

// stats
GET kibana_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "stats_price":{
      "stats": {
        "field": "taxful_total_price"
      }
    }
  }
}
```

#### Pipline Aggregation

对聚合结果二次聚合。

根据分析结果输出位置的不同，分为两类：

1. sibling：结果和现有分析结果同级

   max bucket、min bucket、avg bucket、sum bucket、stats bucket、extended stats bucket、percentiles bucket

2. parent：结果内嵌到现有的聚合分析结果中

   derivative(求导)、cumultive sum(累计求和)、moving function(滑动窗口)

   只适用于父聚合为：histogram 或 date_histogram

> 一般带buckets_path的就是pipline聚合。

```
// sibling  求平均价格最低的那个用户
GET kibana_sample_data_ecommerce/_search?size=0
{
  "aggs": {
    "user_term": {
      "terms": {
        "field": "user",
        "size": 10                           // 子聚合只会从size中的聚合结果计算，多余没显示的不计算
      },
      "aggs": {
        "avg_price": {
          "avg": {
            "field": "taxful_total_price"
          }
        }
      }
    },
    "min_price_by_user":{
      "min_bucket": {
        "buckets_path": "user_term>avg_price"   // 聚合路径，层级关系
      }
    }
  }
}

// parent 对每个分桶的平均值累计求和
GET kibana_sample_data_ecommerce/_search?size=0
{
  "aggs": {
    "price_histogram": {
      "histogram": {
        "field": "taxful_total_price",
        "interval": 50
      },
      "aggs": {
        "avg_price": {
          "avg": {
            "field": "taxful_total_price"
          }
        },
        "total_price": {
          "cumulative_sum": {
            "buckets_path": "avg_price"            // 注意，这里的路径是从最近的一个aggs开始的
          }
        }
      }
    }
  }
}
```

#### Matrix Aggregation

对多个字段操作并提供一个结果矩阵

#### 聚合的作用范围

es聚合默认的作用范围是query的查询结果集。

支持改变聚合的作用范围

1. Query

   使用query的查询结果聚合。

   ```
   GET kibana_sample_data_ecommerce/_search
   {
     "size": 0, 
     "query": {
       "range": {
         "taxful_total_price": {
           "gte": 100,
           "lte": 200
         }
       }
     },
     "aggs": {
       "user_term": {
         "terms": {
           "field": "user",
           "size": 10
         }
       }
     }
   }
   ```

2. Filter

   可以在具体某一个聚合中，使用filter结果集聚合，而不影响其他聚合。

   ```
   GET kibana_sample_data_ecommerce/_search
   {
     "size": 0, 
     "aggs": {
       "price_range": {
         "filter": {
           "range": {
             "taxful_total_price": {
               "gte": 100,
               "lte": 200
             }
           }
         },
         "aggs": {
           "user_term": {
             "terms": {
               "field": "user",
               "size": 10
             }
           }
         }
       },
       "avg_price":{
         "avg": {
           "field": "taxful_total_price"
         }
       }
     }
   }
   ```

3. Post_Filter

   同时返回聚合结果、返回匹配某个聚合结果的原文档。

   ```
   GET kibana_sample_data_ecommerce/_search
   {
     "aggs": {
       "user_term": {
         "terms": {
           "field": "user",
           "size": 10
         }
       }
     },
     "post_filter": {
       "match":{
         "user":"tariq"
       }
     }
   }
   ```

4. Global

   在某个聚合中，使用所有文档查询，query的结果集失效。

   ```
   GET kibana_sample_data_ecommerce/_search
   {
     "query": {
       "range": {
         "taxful_total_price": {
           "gte": 100,
           "lte": 200
         }
       }
     },
     "size": 0, 
     "aggs": {
       "avg": {
         "avg": {
           "field": "taxful_total_price"
         }
       },
       "all_avg":{
         "global": {},
         "aggs": {
           "all_avg": {
             "avg": {
               "field": "taxful_total_price"
             }
           }
         }
       }
     }
   }
   ```

#### 聚合的排序

默认是根据_count文档数降序排列。

支持使用某个字段、某个子聚合排序。

```
GET kibana_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "user_term": {
      "terms": {
        "field": "user",
        "size": 10,
        "order": [
          {"_count": "asc"},
          {"_key":"desc"}
        ]
      }
    }
  }
}

GET kibana_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "user_term": {
      "terms": {
        "field": "user",
        "size": 10,
        "order": [{
          "stats_price.min": "asc"
        }]
      },
      "aggs":{
        "stats_price":{
          "stats": {
            "field": "taxful_total_price"
          }
        }
      }
    }
  }
}
```

#### 精准度问题

<img src="/Users/sunruyu/Library/Application Support/typora-user-images/image-20210316222642462.png" alt="image-20210316222642462" style="zoom:30%;" />

term aggregation:

doc_count_error_upper_bound：被遗漏的term分桶，包含的问档，有可能的最大值
sum_other_doc_count：除了返回结果bucket的terms之外，其他terms的文档数（总数-返回的总数）

解决term aggregation不准的问题：提升shard_size的参数

1. 数据量不大时，设置主分片为1。

2. 在分布式数据上，设置shard_size参数，提高精确度。原理是：额外从shard上多获取数据，提高准确度。

   默认 shard_size = (size * 1.5 + 10)

```
GET kibana_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "user_term": {
      "terms": {
        "field": "user",
        "size": 10,
        "shard_size": 4,
      }
    }
  }
}
```

### 重建索引

#### update by query

在现有索引上重建。

适用于增加子字段的时候。

```
// 自动创建一个索引，分词器是standard
PUT my_index/_doc/1
{
  "content":"elasticsearch rocks"
}

// 此时想通过"rock"也可以搜到结果，可以通过添加english分词器实现
// 更新mapping
PUT my_index/_mapping
{
  "properties": {
    "content":{
      "type": "text",
      "fields": {
        "keyword":{
          "type":"keyword",
          "ignore_above":256
        },
        "english":{
          "type":"text",
          "analyzer":"english"
        }
      }
    }
  }
}

// 重新索引
POST my_index/_update_by_query?conflicts=proceed

// 搜索，"rock"可以被搜到
GET my_index/_search
{
  "query": {
    "term": {
      "content.english": {
        "value": "rock"
      }
    }
  }
}
```

#### reindex

在其他索引上重建。

使用于要修改当前mappings、settings、跨集群重建。

注意：source的_source需要enabled

**同一集群重建**

```
POST _reindex
{
  "source": {
    "index":"xxx"
  },
  "dest": {
    "index":"yyy"
  }
}
```

**不同集群重建**
需要设置elasticsearch.yml文件，添加白名单，并重启实例。

`reindex.remote.whitelist:"otherhost:9200, another:9200, 127.0.10.*:9200, localhost:*"`

```
POST _reindex
{
  "source": {
    "remote": {
      "host": "http://otherhost:9200"
    }, 
    "index":"xxx",
    "query": {
      "match": {
        "FIELD": "TEXT"
      }
    }
  },
  "dest": {
    "index":"yyy",
    "op_type":"create"      // 只有文档在目标文档中不存在时才会创建，存在则忽略
  }
}
```

异步reindex

```
POST reindex?wait_for_completion=false    //会返回一个taskId
GET _tasks/<taskId>  // 根据taskId查看是否reindex完成
```




## 分布式特性

###节点

每个节点启动后，会分配一个UID，保存在data目录下。

-E node.name=xxxx 指定节点名称。

**coordinating node**：

协调节点。处理请求的节点，将请求路由到正确的节点。如，创建索引，需要master节点处理。扮演load balance的角色。

负责搜索结果的reduce、gather。

所有节点默认都是coordinating node，通过将其他类型都设置为false，可以使其成为专用的coordinating node。

**data node**：

可以保存数据的节点。解决**数据水平扩展**和**数据单点**的问题。

启动后，默认就是数据节点。可以node.data=false禁止。

**master node**：

处理创建、删除索引等请求。

决定分片被分配到哪个节点。

更新并维护Cluster State。

master节点非常重要，在部署上需要考虑解决单点的问题。可以为集群设置多个master节点，每个节点只承担单一角色。

**master eligible node**：

一个集群支持配置多个master eligible节点，这些节点可以在必要时参与选主流程，成为master节点。

每个节点启动后，默认是master eligible节点。

node.master=false 禁止

当一个集群第一个master eligible节点启动时，会将自己选举成master节点。

**ingest node：**

默认每个节点都是ingest node。

具有预处理的能力，可拦截index或bulk api请求。对数据进行转换，并重新返回给index或bulk api。

无需logstash，就可以进行数据的预处理。如：设置默认值、对字段值split。

支持设置painless脚本，对数据进行更加复杂的加工。

###cluster state

维护了一个集群中：所有节点信息、所有索引及其mapping和setting信息、分片的路由信息。

每个节点上都保存了集群的状态信息。

但只有master节点可以修改集群的状态信息，并负责同步给其他节点。

###选主流程

节点互相ping对方，nodeId小的会被选举为主节点。

一旦发现被选中的主节点丢失，就会选举出新的master节点。

###脑裂问题

是分布式系统的经典问题。指当网络出现问题，一个节点和其他节点无法连接。

如：有node1、node2、node3三个节点。当节点1网络断开，节点1选择自己作为master节点，组成一个集群；节点2、3选出了节点3作为master节点；分别维护cluster state。当网络恢复时，出现了两个master，无法正确恢复。

如何避免脑裂问题？

设置quorum（判定边界），只有当集群的节点数大于quorum才能进行选举。

quorum=(master eligible节点总数/2)+1

这个值7.x开始无需手动配置。

节点数不要设为2，2/2+1=2，永远不会节点数>2，依然会出现脑裂问题。

###分片

**主分片**

提升系统存储容量。

通过主分片，将数据分布在所有Data Node上。实现存储的**水平扩展**。

创建索引时指定，不能更改；如需更改，要重建索引。

**副本分片**

提高数据可用性：一旦主分片丢失，副本可以顶上。副本分片必须与主分片分配在不同节点上。

提高读取吞吐量

副本分片由主分片同步，副本分片数可以动态调整。

**分片数的设定**

主分片数过小：如果索引增长很快，集群无法通过增加节点的方式对索引的数据扩展。

主分片数过大：单个shard容量很小，一个节点上有过多分片，影响性能。

副本分片过多：影响写入性能

### 分片的生命周期

**倒排索引不可变性**

倒排索引一旦生成，不可改变。

es中的shard对应lucene的Index，lucene的Index由多个segment汇总而成。一个搜索结果是由多个segment汇总而成（注意：搜的是segment）。

好处：无需考虑并发写文件的问题/方便读入内核的文件缓存，提升性能/数据可以被压缩。

lucene中有一个文件，叫commit point，用来记录所有segment信息。

删除的文档，保存在.del文件中。搜索到的结果会在.del文件再过滤。

**refresh**

文档创建的过程：一个新的文档，会先写入到index buffer中，过一段时间才会执行refresh，将index buffer的数据写入到segment中。写入到了segment中后，数据才会被搜索到。

refresh不执行fsync操作。

refresh的频率默认1s，可通过index.refresh_interval设置。

当index buffer被占满时，会触发refresh，默认是jvm的80%。

如果系统有大量数据写入，就会产生很多个segment，1s产生一个，一小时就产生3600个。

**transaction log**

segment写入文件的过程相对耗时，因此refresh时，先将segment写入文件系统缓存，以开放查询。

因为是写入缓存，为了保证断点数据不丢失，引入了transaction log。新文档写入时，同时写入index buffer和transaction log。transaction log默认落盘，每个分配有一个transaction log。系统重新启动时，数据可以从transaction log恢复。

refresh时，会清空index buffer，transaction log不会被清空。

**flush**

先调用refresh，清空index buffer，写入到segment。然后调用fsync，将缓存中的segment写入磁盘。最后清空transaction log。

默认30min执行一次。

当transaction log被占满时（默认512M），也会执行一次。

**merge**

每次flush，都会将segment写入到磁盘，时间一长，segment就会很多，需要被定期处理。

merge时，会将多个segment合并成一个segment；同时，会对.del中删除的文档做一个真正的删除。

es和lucene会自动做merge操作。

手动merge：`POST my_index/_forcemerge`

###故障转移

如一个主分片不可用了。只要设置了副本分片，其中一个副本分片立即会将自己提升为主分片。同时会将自己的数据分配到一个新的replica上。

![image-20210314220029440](/Users/sunruyu/Library/Application Support/typora-user-images/image-20210314220029440.png)

###集群健康状态

`GET _cluster/health`

green：所有主分片和副分片均可用

yellow：所有主分片可用，副本分片不可用

red：部分主分片不可用

### 文档分布式存储

文档存储在分片上，主分片和副本分片。

**文档到分片的映射算法**

目标：确保文档能均匀分布到所有分片上，充分利用硬件资源，避免部分机器空闲，部分机器繁忙。

实时计算：通过文档1，自动算出，需要去哪个分片上获取文档。

shard=hash(_routing)%number_of_primary_shards   

 (取完模后shard的取值范围是[0,number_of_primary_shards))

_routing默认是文档id

可以自行设置_routing数值，可以让相同国家的商品，都分配到指定的shard。

这个算法也是设置了主分片数后，不能随意更改的原因。

```
PUT my_index/_doc/100?routing=bigdata
{
	"title":"Mastering Elasticsearch",
	"body":"Let‘s Rock"
}
```

### 分布式查询

**运行机制：query then fetch**

elasticsearch搜索，会分两部分进行：

Query阶段：

如有三个主分片，一个副本分片的集群。搜索时，coordinating节点会在主副分片中随机查找3个分片，发送查询请求。被选中的查询执行查询，然后排序。每个分片都会返回**From+Size**个排序后的**文档id和排序值**给coordinating节点。

Fetch阶段：

coordinating node会将Query阶段从每个分片获取的排序后的文档id重新排序。选取**[From,From+Size)**个文档。以multi get的方式，到相应的分片获取详细的文档数据。

**query the fetch缺点**

性能问题：每个分片需要查的文档数From+Size(因为天生就要支持排序_score)，最终协调节点需要处理num_of_shard*(From+Size)个文档。所以说es不推荐深度分页。

相关性算分：每个分片都基于自己分片上的数据进行相关度算分。会导致有打分偏离的情况，特别是数据量很少时。

**解决算分不准的方法**

数据量不大时，可以将主分片设置为1。

数据量足够大时，保证稳定均匀分布在各个分片上。

指定`_search?search_type=dfs_query_then_fetch`：去各个分片搜集每个分片的词频和分档频率，然后完整的进行一次相关性算分。会耗费更多cpu和内存，性能低下，不建议使用。

### 分布式排序

elasticsearch默认采用相关性算分降序排序。

**排序过程**

排序时针对字段原始内容进行排序，倒排索引无法发挥作用。需要用到**正排索引**，通过文档id和字段快速得到字段原始内容。

```
GET kibana_sample_data_ecommerce/_search
{
  "query": {
    "match_all": {}
  },
  "sort": [
    {
      "order_date": {
        "order": "desc"
      }
    },
    {
      "_score": {          // 使用_score排序时，返回的_score有值。不使用_score排序，_score为null
        "order":"desc"
      }
    }
  ]
}
```

**实现排序两种方式：doc values vs field data**

|          | doc values(采用列存储)                                       | field data                                   |
| -------- | ------------------------------------------------------------ | -------------------------------------------- |
| 何时创建 | 索引时，和倒排索引一起创建                                   | 搜索时动态创建                               |
| 创建位置 | 磁盘文件                                                     | JVM heap                                     |
| 优点     | 避免大量内存占用                                             | 索引速度快，不占用额外存储空间               |
| 缺点     | 降低索引速度，占用额外磁盘空间                               | 文档过多时，动态创建开销大，占用过多JVM heap |
| 缺省值   | 2.x及以上默认开启                                            | 1.x及以前默认开启                            |
| 设置方式 | dac_values:false                                             | field_date:true                              |
| 调整方式 | 索引后，如果更改，需要reindex。明确不需要**排序和聚合分析**时，可以关闭 | 可以随时开启或关闭。text字段如需排序必须开启 |

### 分页与遍历

**From/Size**

为了深度分页的性能问题，默认from+size不能大于1w个文档。

适用：只查询顶部文档

```
GET my_index/search
{
	"from":10,
	"size":20,
	"query":{
		"match_all":{}
	}
}
```

**Seach After**

避免深度分页的性能问题，实时获取下一页文档信息。

通过search_after的定位，将每次处理的数据控制在Size范围内。

不支持指定页数From。

只能往下翻。

sort需保证值唯一，可以引入_id来保证。

适用：分页

```
// 首先第一次查询要指定sort
GET kibana_sample_data_ecommerce/_search
{
  "size": 1, 
  "query": {
    "match_all": {}
  },
  "sort": [              // 返回"sort":["740002"]
    {
      "order_id": {
        "order":"desc"
      }
    }
  ]
}
// 然后根据上次返回的sort值，继续搜索
GET kibana_sample_data_ecommerce/_search
{
  "size": 1, 
  "query": {
    "match_all": {}
  },
  "search_after":[
    "740002"
  ],
  "sort": [
    {
      "order_id": {
        "order":"desc"
      }
    }
  ]
}
```

**scroll**

创建一个快照，有新的数据写入以后无法被查到。

适用：扫描全部文档

```
GET kibana_sample_data_ecommerce/_search?scroll=5m    // scroll快照存活时间
{
  "size": 2, 
  "query": {
    "match_all": {}
  }
}

GET _search/scroll
{
  "scroll":"1m",
  "scroll_id":"DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAVzoWZ3FwWHNQXzlTUGlZMEIxNnNnSG1qZw"
}
```

### 并发读写

并发控制大概分两种：

悲观锁：假定有变更冲突的可能，对资源加锁，防止冲突。如：数据库行锁。

乐观锁：假定冲突时不会发生的，不会阻塞正在尝试的操作。如果数据再读写中被修改，更新会失败。应用程序决定如何解决冲突，如：尝试重试、使用新的数据、给用户报错。

elasticsearch使用的是乐观锁。

```
// 内部锁控制并发
PUT my_index/_doc/1?if_seq_no=0&if_primary_term=1      // _seq_no+_primary_term=_version
{
   "content":"new doc1"
}
// 外部锁控制并发   适用：如mysql中有个版本号   经测试只使用index，update不行？
PUT my_index/_doc/1?version=15&version_type=external    // 执行之后_version会被设为15
{
   "content":"new doc2"
}
```



## 数据建模

"范式化"对频繁更新更友好，但往往查询时需要join多张表。关系型数据库往往是更范式化的。

elasticsearch往往考虑"反范式"的设计，不擅长处理关联关系。读取更快、无需行锁、无需表连接。

### 对象搜索

es存储时，JSON格式会被处理成扁平的键值对结构。

每次更新，需要重新索引整个对象。

```
// 对象搜索，可以搜到doc1
PUT my_index/_doc/1
{
  "title":"小时代",
  "user":{
    "first_name":"郭",
    "last_name":"敬明"
  }
}
GET my_index/_search
{
  "query": {
    "bool": {
      "must": [
        {"match": {
          "user.first_name": "郭"
        }},
        {"match": {
          "user.last_name": "敬明"
        }}
      ]
    }
  }
}

// 含有数据的对象搜索，也会搜到doc1。与直观不太符
// 是因为JSON处理成扁平结构后为    user.first_name=["郭","谢"]   user.last_name=["敬明","依琳"]
// 可以使用nested对象解决
PUT my_index2/_doc/1
{
  "title":"生死时速",
  "user":[
      {
        "first_name":"郭",
        "last_name":"敬明"
      },
      {
        "first_name":"谢",
        "last_name":"依琳"
      }
    ]
}
GET my_index2/_search
{
  "query": {
    "bool": {
      "must": [
        {"match": {
          "user.first_name": "郭"
        }},
        {"match": {
          "user.last_name": "依琳"
        }}
      ]
    }
  }
}
```

### Nested Data Type

允许数组对象中的对象被独立索引。解决对象搜索的不足。

在内部，nested文档会被保存在两个lucene文档中，在查询时做join处理。

每次更新，需要重新索引整个对象，包括根对象和嵌套对象。

父文档删除，子文档也会被删除。

```
// 创建mapper
PUT my_index3
{
  "mappings": {
    "properties": {
      "title":{
        "type": "text"
      },
      "user":{
        "type": "nested",      // 嵌套类型
        "properties": {
          "first_name":{
            "type":"keyword"
          },
          "last_name":{
            "type":"keyword"
          }
        }
      }
    }
  }
}

PUT my_index3/_doc/1
{
  "title":"生死时速",
  "user":[
      {
        "first_name":"郭",
        "last_name":"敬明"
      },
      {
        "first_name":"谢",
        "last_name":"依琳"
      }
    ]
}
// 与对象搜索不同，此时搜不到结果
GET my_index3/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "nested": {                       //搜索nested关系，需要指定path
            "path": "user",
            "query": {
              "bool": {
                "must": [
                    {"match": {
                      "user.first_name": "郭"
                    }},
                    {"match": {
                      "user.last_name":"依琳"
                    }}
                ]
              }
            }
          }
        }
      ]
    }
  }
}
// 嵌套的聚合搜索
GET my_index3/_search?size=0
{
  "aggs": {
    "user": {
      "nested": {                         // 指明是nested，并加入子聚合
        "path": "user"
      },
      "aggs": {
        "first_name": {
          "terms": {
            "field": "user.first_name",
            "size": 10
          }
        }
      }
    }
  }
}
```

### 父子关系

解决nested更新，需要重新索引整个文档的不足。

父文档和子文档是两个独立的文档，类似关系型数据库。

更新父文档不会影响子文档，更新或删除子文档也不会影响父文档。

```
// 创建父子关系的mapping
PUT my_index
{
  "mappings": {
    "properties": {
      "blog_comment_rel":{
        "type": "join",         // 指定是父子关系类型
        "relations":{
          "blog":"comment"      // 左边blog指父文档名称，右边comment指子文档名称
        }
      },
      "title":{
        "type": "text",
        "fields": {
          "keyword":{
            "type":"keyword"
          }
        }
      }
    }
  }
}

// 创建一个父文档的索引
PUT my_index/_doc/blog1
{
  "title":"blog1",
  "blog_comment_rel":{
    "name":"blog"             // 通过name指定是父文档
  }
}

// 创建子文档的索引
PUT my_index/_doc/comment1?routing=blog1    // 子文档必须要写routing，使其与父文档索引到同一个分片上
{
  "title":"comment1",
  "blog_comment_rel":{
    "name":"comment",            // 通过name指定是子文档
    "parent":"blog1"             // 指定其父文档的id
  }
}

// 查看文档
GET my_index/_search          // 父子文档都是文档，在同一个索引上，会全部返回单独的父子文档
GET my_index/_doc/comment1?routing=blog1    // 只会返回子文档，必须要加routing参数
GET my_index/_doc/blog1       // 只会返回父文档

// parent_id,返回父文档为blog1的子文档
GET my_index/_search
{
  "query": {
    "parent_id":{
      "type":"comment",
      "id":"blog1"
    }
  }
}

// has_parent  根据符合查询条件的父文档，返回子文档
GET my_index/_search
{
  "query": {
    "has_parent": {
      "parent_type": "blog",
      "query": {
        "match": {
          "title": "blog1"
        }
      }
    }
  }
}

// has_child   根据符合查询条件的子文档，返回父文档
GET my_index/_search
{
  "query": {
    "has_child": {
      "type": "comment",
      "query": {
        "match": {
          "title": "comment1"
        }
      }
    }
  }
}

// 单独更新子文档
PUT my_index/_doc/comment1?routing=blog1
{
  "title":"comment1",
  "blog_comment_rel":{
    "name":"comment",
    "parent":"blog"
  }
}
```

### 嵌套对象VS父子文档

|          | Nested Object                        | Parent/Child                       |
| -------- | ------------------------------------ | ---------------------------------- |
| 优点     | 文档存储在一起，读取性能高           | 父子文档可以独立更新               |
| 缺点     | 更新嵌套的子文档时，需要更新整个文档 | 需要额外的内存维护关系，读取性能差 |
| 适用场景 | 文档偶尔更新，查询为主               | 子文档频繁更新                     |

### 最佳实践

1. 不需要被搜索：index=false

2. 不需要被搜索、排序、聚合分析：enabled=false

3. 不需要归一化数据时：index_options/Norms=false

4. 不需要排序或聚合分析：doc_values/fielddata=false

5. 更新频繁，聚合查询频繁的keyword字段：eager_global_ordinals=true

6. 配合额外的储存时：

   _source.enabled=false   不存储原始内容，可以节省磁盘开销，适用于指标型数据。

   _store=true  存储该字段的原始内容，一般配置  _source.enabled=false使用。

   没有_source，无法reindex、无法update。

   大部分情况不建议这样使用。

   有一种使用的情况：对title和content进行搜索，而content内容过多，会导致_source过大，增加磁盘开销和网络间传输速度。
   
   ```
   PUT my_index
   {
     "mappings": {
       "_source": {
         "enabled": false     // 不存储原文档
       },
       "properties": {
         "views":{
           "type": "byte",
           "store": true      //views字段存储原文档
         },
         "content":{
           "type": "text"
         }
       }
     }
   }
   
   PUT my_index/_doc/1
   {
     "views":100,
     "content":"我和你不一样"
   }
   
   // _source没有数据，views也不会显示
   GET my_index/_search   
   
   // 想要显示存储的原文档，需要使用stored_fields显示指定，结果再fields中返回
   GET my_index/_search
   {
     "stored_fields": ["views"]
   }
   
   // 没保存原文档依然可以被搜索、聚合
   GET my_index/_search
   {
     "stored_fields": ["views"],
     "query": {
       "match": {
         "content": "我"
       }
     }
   }
   ```

7. 避免过多字段

   mapping信息保存在Cluster State中，数据量过大，因为Cluster State需要和所有节点同步，对集群性能会有影响。

   删除或修改字段，需要reindex。

   默认最大字段1000。

   更改字段最大限定数：settings -> `index.mapping.total_fields.limit`

8. 生产环境尽量不要打开dynamic，会导致字段不可控，增加很多额外的字段。

   该设置可以随时更改，不需要reindex。

9. 避免正则查询

   正则、通配符、前缀查询这几个term查询性能不太好。

10. 避免空值引起的聚合不准

    ```
    PUT my_index/_doc/1
    {
      "rate":5
    }
    PUT my_index/_doc/2
    {
      "rate":null
    }
    // 此时avg聚合结果是5
    GET my_index/_search?size=0
    {
      "aggs": {
        "avg_res": {
          "avg": {
            "field": "rate"
          }
        }
      }
    }
    // 为null设置默认值，此时avg聚合结果是2.5
    PUT my_index
    {
      "mappings": {
        "properties": {
          "rate":{
            "type": "long",
            "null_value": "0"
          }
        }
      }
    }
    ```

11. 为索引的mapping加入_meta信息

    mapping不允许更新删除字段，所以经常需要reindex。

    加入_meta信息可以进行更好的版本控制。

    同时将mapping文件放入git管理。

    ```
    PUT my_index/_mapping
    {
      "_meta":{
        "mapping_version":"v1.2.1"
      }
    }
    ```

    

## ingest pipeline

processor：es对一些加工行为进行的包装。有很多内置的processor，也可以通过插件的方式，实现自己的processor。

pipeline：管道，会对通过的数据按顺序进行加工。是一堆processor的集合。

### 创建一个pipline

```
PUT _ingest/pipeline/my_pipeline
{
  "processors": [
    {
      "split": {
        "field": "tags",
        "separator": ","
      },
      "set": {
        "field": "view",
        "value": "0"
      }
    }
  ]
}
```

### 查看一个pipline

```
GET _ingest/pipeline/my_pipeline
```

### simulate pipeline

一个pipeline的模拟器。

```
// 使用自定义的pipeline
GET _ingest/pipeline/_simulate
{
  "pipeline":{
    "description":"测试split",
    "processors":[
      {
        "split":{                            // split processor
          "field":"tags",
          "separator":","
        }
      }
    ]
  },
  "docs":[                                   // 测试数据
    {
      "_index":"my_index",
      "_id":"1",
      "_source":{
        "tags":"hadoop,elasticsearch,spark"
      }
    },
    {
      "_index":"my_index",
      "_id":"2",
      "_source":{
        "tags":"openstack,k8s"
      }
    }
  ]
}

// 使用现有的pipline
GET _ingest/pipeline/my_pipeline/_simulate
{
  "docs":[
    {
      "_index":"my_index",
      "_id":"1",
      "_source":{
        "tags":"hadoop,elasticsearch,spark"
      }
    },
    {
      "_index":"my_index",
      "_id":"2",
      "_source":{
        "tags":"openstack,k8s"
      }
    }
  ]
}
```

### 使用pipeline

```
PUT my_index/_doc/1?pipeline=my_pipeline
{
  "tags":"hadoop,elasticsearch,spark"
}
```

## painless script

专门为es设计，扩展了java的语法。

支持所有Java的数据类型及Java API子集。

高性能/安全。

支持显示类型或动态定义类型。

**用途：**

对文档字段进行加工处理：script field(对返回的数据提前计算)、Function Score(对文档算分进行处理)

ingest pipline中执行脚本。

reindex、update by query时，对数据进行处理。

**访问字段时，不同的上下文有不同的语法：**

| 上下文                   | 语法                   |
| ------------------------ | ---------------------- |
| Ingestion、Index、Delete | ctx.field_name         |
| Update                   | ctx._source.field_name |
| Search&Aggregation       | doc["field_name"]      |

```
GET _ingest/pipeline/_simulate
{
  "pipeline":{
    "description":"测试split",
    "processors":[
      {
        "split":{
          "field":"tags",
          "separator":","
        }
      },
      {
        "script":{                        // line script，使用painless脚本，增加一个长度字段
          "source":"""
            ctx.content_length = ctx.content.length()
          """
        }
      }
    ]
  },
  "docs":[
    {
      "_index":"my_index",
      "_id":"1",
      "_source":{
        "tags":"hadoop,elasticsearch,spark",
        "content":"I like swimming"
      }
    }
  ]
}
```

**保存script**

```
// stored script   创建一个script，对views字段增加参数new_views的值
PUT _scripts/my_script
{
  "script":{
    "lang":"painless",
    "source": """
      ctx._source.views += params.new_views 
    """
  }
}
// 用id，使用已有的script
POST my_index/_update/1
{
  "script":{
    "id":"my_script",
    "params":{
      "new_views":100
    }
  }
}
```

**脚本缓存**

脚本编译的开销比较大，es会将脚本编译后缓存在cache中。

line script、stored script都会被缓存。

script.cache.max_size  设置最大缓存数，默认缓存100个脚本。

script.cache.expire   设置缓存过期时间

script.cache.compilations_rate  默认5min最多75次编译 (75/5min)

## 数据保护

### 集群身份认证

1. 认证体系基本类型：

   用户名和密码

   密钥或kerberos票据

2. Reamls：X-Pack中的认证服务

   内置realms（免费）：File/Native（用户名密钥保存在elasticsearch中）

   外置realms（收费）：LDAP、Active Directory、PKI、SAML、Kerberos

3. RBAC用户鉴权

   Role Base Access Control，定义一个角色，并分配一组权限。权限包括索引级，字段集，集群集的不同操作。通过将角色分配给用户，使得用户拥有这些权限。

   分为：

   User：内置了一些用户

   Role：内置了一些角色

   Permission：一系列的Privilege权限

   Privilege：定义用户一系列的权限操作

   ```
   // 打开认证与授权
   xpack.security.enabled=true
   // 为默认用户生成密码
   bin/elasticsearch-setup-passwords auto|interactive
   // kibana.yml中配置连接es的密码
   elasticsearch.username:"kibana"
   elasticsearch.password:"pwd"
   ```

### 集群内部安全通信

es集群内部通过9300端口通信，这些内部通信的数据也需要加密，避免抓包，敏感数据泄露，如：别人也起个节点加入到当前集群获取信息。

解决方式：为节点创建证书

TLS协议要求Trusted Certificate Authority（CA）签发的X.509的证书。

证书认证的不同级别：

Certificate：节点加入需要使用相同CA签发的证书

Full Verification：节点加入需要相同CA签发的证书，还需要验证Host name或IP地址

No Verification：任何节点都可以加入

https://www.elastic.co/guide/en/elasticsearch/reference/7.2/configuring-tls.html

  ### 集群与外部通信安全

1. 开启es的https

   ```
   xpack.security.http.ssl.enabled:true
xpack.security.http.ssl.keystore.path:certs/elastic-certificates.p12
   xpack.security.http.ssl.truststore.path:certs/elastic-certificates.p12
   ```
   
2. kibana加密连接es

   https://www.elastic.co/guide/en/kibana/7.2/configuring-tls.html#configuring-tls-kib-es

	```
   // 使用openssl将es的p12证书生成pem证书
   openssl pkcs12 -in elastic-certificates.p12 -cacerts -nokeys -out elasticsearch-ca.pem

   // 配置es连接
   elasticsearch.hosts:["https://<es_host>:9200"]
   elasticsearch.ssl.certificateAuthorities:["path/to/elasticsearch-ca.pem"]
   ```

3. 开启kibana的https

   https://www.elastic.co/guide/en/kibana/7.2/configuring-tls.html#configuring-tls-browser-kib

   ```
   // es证书生成工具
   bin/elasticsearch-certutil cert -name kibana-server -dns localhost,127.0.0.1

   // 转换证书格式
   openssl pkcs12 -in kibana-server.p12 -clcerts -nokeys -out kibana-server.crt
   openssl pkcs12 -in kibana-server.p12 -nocerts -nodes -out kibana-server.key

   // 配置kibana.yml文件
   server.ssl.enabled: true
   server.ssl.certificate: "/path/to/kibana-server.crt"
   server.ssl.key: "/path/to/kibana-server.key"
   ```

## 集群管理

### 配置单一责任节点

好处：可以为不同节点使用不同配置的机器

1. data node

   data.node:true

   master.node:false

   ingest:false

   好配的cpu、ram、磁盘

2. master eligible node

   data.node:false

   master.node:true

   ingest:false

   低配的cpu、ram、磁盘

   一般生产环境配置3台。

   避免coordinating node的OOM影响整个集群。

3. ingest node

   data.node:false

   ingest.node:true

   master.node:false

   高配cpu、中配ram、低配磁盘

4. coordinating node

   data.node:false

   master.node:false

   ingest.node:false

   中/高配cpu、中/高配ram、低配磁盘

   建议将kibana部署在coordinating node

### 使用shard filtering实现Hot Warm架构

https://www.elastic.co/guide/en/elasticsearch/reference/7.2/shard-allocation-filtering.html

适用于Time based类型的数据。

Hot节点：通常使用SSD(固态硬盘)、高CPU、高RAM，索引不断有新文档写入。

Warm节点：通常使用HDD(机械硬盘)，没有新数据写入，同时也不会有大量查询。

1. 标记节点

   elasticsearch.yml中指定 `node.attr.my_node_type=hot`，属性可以是任何key/value。

   通过`GET _cat/nodeattrs?v` 查看集群节点的属性。

2. 创建索引时，将其创建再hot节点上

   ```
   // index.routing.allocation 有三个类型：include、exclude、require
   PUT my_index
   {
     "settings": {
       "index.routing.allocation.require.my_node_type":"hot"
     }
   }
   ```

3. 随着数据使用的减少，将其设为warm节点

   ```
   PUT my_index/_settings
   {
   	"index.routing.allocation.require.my_node_type":"warm"
   }
   ```

   index.routing.allocation是可以动态设置的，设置之后es会自动帮我们allocate，把数据移到warm节点。

### Rack(机架) awareness

将同一索引的主副分片分配到不同的物理机架上，可以防止一个机架断电后导致数据丢失。

同样可以通过node.attr标记节点的方式，让es知道它在哪个机架上，以此防止主副分片在同一个机架上。

   ```
// elasticsearch.yml
node.attr.my_rack_id=rack1

// 使用my_rack_id将副本分配到不同的机架
PUT _cluster/_settings
{
	"cluster.routing.allocation.awareness.attributes":"my_rack_id"
}

// 该设置可以动态更改
PUT _cluster/_settings
{
	"cluster.routing.allocation.awareness.attributes":"my_rack_id",
	// 如果一个集群的两个节点都在rack1上，我们可能会不希望出现这种情况，这个设置副本分片不会被分配
	"cluster.routing.allocation.awareness.force.my_rack_id.values":"rack1,rack2"
}
   ```

### 分片的设计

日志类：单个分片控制在50GB以内。

搜索类：单个分片控制在20GB以内。

es的分配策略会保证节点上的分片数大致相同。

不均衡案例：当一个集群数据满了时，增加一个节点，此时老节点因为没有地方分配了，导致新的索引都分配到了新增的节点，导致热点数据集中，会产生性能问题。

```
// 防止分片集中在同一台机器
index.routing.allocation.total_shards_per_node = 1
cluster.routing.allocation.total_shards_per_node = 1
```

### 最佳实践

**硬件类：**

搜索场景按照1:10的比例配置内存和硬盘。

日志类按照1:50的比例配置内存和硬盘。

单节点数据在2TB以内，最大不超过5TB。

JVM配置机器内存的一半，不超过32G。

1. 拆分索引

   大量的查询基于一个字段进行filter，该字段又是一个数量有限的枚举值。如：订单所在区域。

   单个索引有大量数据，可以拆分后在查询中指定多个索引实现。

   大量的查询基于一个字段进行filter，该字段数值并不固定。可以启用routing功能。

2. 搜索类

   特点：被搜索的数据集很大，增长相对较慢，数据重要性与时间范围无关。关注的是搜索的相关度。

   主要估算索引的数据量，然后确定分片大小。单个分片不要超过20GB。

3. 基于时间序列的数据

   特点：文档基本不会被更新；用户更多的会查询近期的数据；对写入的性能要求比较高。

   方案：创建time-based索引，索引名字中增加时间信息，按照天/周/月的方式划分。可以对索引进行老化处理。使用Date Match api实现。

```
   // 注意要转义 /<logs-{now/d}>/_search   2019-08-01T00:00:00  -> logs-2019.08.01
   POST /%3Clogs-%7Bnow%2Fd%7D%3E/_search
```

   配合index alias。

**网络类：**

单个集群不要跨数据中心部署。

节点之间的hops(跳跃数)越少越好。

如果有多块网卡，transport和http绑定到不同的网卡，并设置不同的防火墙rules。

按需为coordinating node和ingest node配置复杂均衡。

**索引类：**

关闭自动创建index

   ```
PUT _cluster/settings
{
  "persistent": {
    "action.auto_create_index":false
  }
}
   ```

关闭自动创建mapping

**通信类：**

es、kibana配置安全功能：身份认证、索引字段级别的安全控制。

节点间加密通信。

使用https。

audit log。

## 上线清单

es支持Development和Production两种模式。

通过http.host和transport.bind_host来区分以哪种方式来运行。

如果是Production Mode模式，启动时必须通过所有的bootstrap检测，否则启动失败。

bootstrap分为两大类：

1. JVM Checks

   在config/jvm.options配置

   **heap size check**

   xms和xmx设置成一样，避免heap resize引发停顿。

   xms和xmx不超过物理内存的50%，剩下的堆内存Lucene会利用起来。

   单个节点不超过32G，可以利用zero-based compressed oops内存对象指针压缩技术。

   **client JVM check**

   OpenJDK有client和server两种模式，生产环境下必须使用server模式。大部分系统下server是默认的模式。

   **关闭jvm swapping**

   **Not use serial collector**

   **OnError or OnOOMError**

   **G1GC**

2. Linux Checks

   **Maximum map count**

   **Maximum size virtual memory**

   **Maximum number of threads**

   `/etc/security/limits.conf`设为`elasticsearch  -  nproc  4096`

   **Max file size**

   操作系统给es的文档最大创建大小有限，而es的translog可能会很大。

   最好给`/etc/security/limits.conf`设为`fsize:unlimited`

   **File descriptor**

   es可能会打开很多个文件，因而需要更改文件描述符的大小

   `/etc/security/limits.conf`设为`elasticsearch  -  nofile  65535`

   **System call filter**



## 集群API设定

集群使用设定的优先级

1. transient settings：临时设定，重启后会消失。会被优先使用。
2. persistent settings：永久设定，重启后不会消失。
3. command line：在启动时通过-E设定的设置。
4. elasticsearch.yml：静态配置。在配置文件中的设定。文件中的设定要尽量简洁，只写必备参数。
5. default value：默认值

```
// 获取集群设定信息，包括默认设定
GET _cluster/settings?include_defaults=true

// 添加集群设置，transient优于persistent，20mb会被使用
PUT _cluster/settings
{
  "transient": {
    "indices.recovery.max_bytes_per_sec":"20mb"
  },
  "persistent": {
    "indices.recovery.max_bytes_per_sec":"50mb"
  }
}

// 通过设置null值，取消设置
PUT _cluster/settings
{
  "transient": {
    "indices.recovery.max_bytes_per_sec":null
  },
  "persistent": {
    "indices.recovery.max_bytes_per_sec":null
  }
}
```

## 监控es集群

**stats相关api**

集群级别： `GET _cluster/stats`

node级别：`GET _node/stats`

索引级别：`GET my_index/_stats`

**task相关api**

`GET _cluster/pending_tasks`

`GET _tasks`或`GET /_cat/tasks`

`GET _tasks/<taskId>`

`POST _tasks/<taskId>/_cancel`

**thread pools相关api**

`GET _nodes/thread_pool`
`GET _nodes/stats/thread_pool`
`GET _cat/thread_pool?v`
`GET _nodes/hot_threads`

**slow log相关api**

支持将分片上，search和fetch阶段的慢查询写入到文件。

支持为query和fetch分布定义阈值。

可以动态设置。

slow log文件通过log4j2.properties配置。

```
PUT my_index/_settings
{
    "index.search.slowlog.threshold.query.warn": "10s",
    "index.search.slowlog.threshold.query.info": "5s",
    "index.search.slowlog.threshold.query.debug": "2s",
    "index.search.slowlog.threshold.query.trace": "500ms",
    "index.search.slowlog.threshold.fetch.warn": "1s",
    "index.search.slowlog.threshold.fetch.info": "800ms",
    "index.search.slowlog.threshold.fetch.debug": "500ms",
    "index.search.slowlog.threshold.fetch.trace": "200ms",
    "index.search.slowlog.level": "info"
}
```

**health相关api**

```
// 查看集群健康状态
GET _cluster/health

// 查看某个索引的健康状态
GET _cluster/health/my_index

// level=indices/shards/cluster  查看哪个索引，哪个shard未分配
GET _cluster/health?level=indices

// 返回第一个未分配shard的真正原因
GET _cluster/allocation/explain
```

## 集群Red与Yellow问题

1. 可以通过`GET _cat/shards?h=index,shard,prirep,state,unassigned.reason`查看shard未被分配的原因。

   INDEX_CREATED：索引全部分片分配完成之前，会有短暂的red，不一定代表有问题。

   CLUSTER_RECOVERED：集群重启时会有这个问题。

   INDEX_REOPENED：open之前之前被close的索引。

   DANGLING_INDEX_IMPORTED：一个节点离开集群期间，有索引被删除，这个节点重新返回时，会导致dangling的问题。

2. 常见问题解决方法

   **是否有节点离线**：通过重启离线的节点解决。

   **配置导致的问题**：修复相关配置。如index.routing.allocation.require.<node.attr>=xxxx写错。

   **磁盘空间限制**：增加节点，或调整副本数。

   **节点返回集群导致的dangling**：直接删除dangling索引。

   **特殊情况使用reroute把一个分片手动从一个节点转移到另一个节点**：

```
   // 将一个分片从一个节点移到另一个节点
   POST _cluster/reroute
   {
     "commands": [
       {
         "move": {
           "index": "my_index",
           "shard": 0,
           "from_node": "node0",
           "to_node": "node1"
         }
       }
     ]
   }

   // 将一个未分配的副本分片，分配到一个节点
   POST _cluster/reroute
   {
     "commands": [
       {
         "allocate": {
           "index": "my_index",
           "shard": 0,
           "node": "node1"
         }
       }
     ]
   }
```

   

3. 增加副本、创建索引等操作，会有短暂的red或yellow，所以设置报警需要有一定的延时。

## 诊断集群的潜在问题

集群是绿色的不一定是没有问题的，我们需要在问题发生前随时监控集群的动向。

阿里推出了EYou——elasticsearch的诊断工具，诊断项分为以下几种。

![image-20210322170733440](/Users/sunruyu/Library/Application Support/typora-user-images/image-20210322170733440.png)

​	es推出了官方诊断工具：https://github.com/elastic/support-diagnostics

## 提升集群写性能

写性能优化目标：增大吞吐量。如：使用_bulk api、多线程写。

1. 降低IO操作

   使用ES自动生成的文档ID(因为自定义id有一个额外的get操作)。

   es相关配置：如`index.refresh_interval`。

2. 降低CPU和存储开销

   减少不必要的分词。

   避免不需要的doc_values。

   文档字段尽量保证顺序相同，可以提高文档的压缩率。

3. 写入和分片的负载均衡

   `index.routing.allocation.total_shard_per_node`

   生产上值可以适当调大一点，避免有一个节点下线后，分片无法正确迁移。

   如：5个节点，5个分片+5个副本。total_shard_per_node=2，但要设成比2大的数。

4. 调整bulk的线程池和队列

   单个客户端的请求体不要太大，官方建议5~15M。

   写入端的bulk请求超时需足够长，建议60s以上。

   写入端尽量将数据轮询打到不同节点。

   索引创建属于计算密集型任务，应使用固定大小的线程池配置。线程数=cpu核数+1，避免过多的上下文切换。

   线程池队列的大小可适当增大，但不要过大，否则占用的内存会成为GC的负担。

5. 优化建模

   es的默认配置已经综合考虑了数据可靠性、搜索实时性、写入速度。一般不要盲目修改。

   **一切优化都是基于高质量的数据建模**。

   index：只需要聚合不需要搜索 false

   norms：不需要算分 false

   dynamic mapping：false

   index_options：控制哪些内容被添加到倒排索引中

   _source：指标型数据可以设为false

6. 有时追求写入速度，需要对搜索实时性或数据可靠性做取舍

   牺牲可靠性：副本设为0，写完再设回去

   牺牲实时性：

   增加refresh interval时间，增大`indices.memory.index_buffer_size`。

   牺牲容灾能力：

   修改translog，默认配置每次请求都会落盘。

   `index.translog.durability`  默认是request，设成sync异步写入。

   `index.translog.sync_interval`  设为60s，每分钟执行一次。

   `index.translog.flush_threshod_size`  默认512M，超过该值会触发flush。

## 提升集群读性能

尽量denormalize。

使用nested类型的数据，查询会慢几倍。

使用parent/child类型的数据，查询会慢几百倍。

避免查询时的script计算，将数据先行计算保存到es中。

尽量使用filter context，利用缓存机制，减少不必要的算分。

严谨使用*开头的通配符。

控制聚合的数量。

避免over sharing。

将不常用的索引老化处理，设为只读，force merge read only的索引，减少segment的数量和内存开销。

## 集群压力测试

1. ES Pref & Elasticsearch-street-test：专门为es设计的测试工具

2. Elastic Rally：官方工具，rally是拉力赛的意思，所以引入了很多拉力赛相关概念帮助理解测试工具。Tournament：定义测试目标，有多个race组成。  esrally list races

   Track：赛道，测试数据和测试场景与策略。esrally list tracks

   car：执行测试方案。不同配置的es实例。

   award：测试结果和报告。

   pipline：压测的流程。earally list pipelines。（from-source-complete / from-source-skip-build / from-distribution / benchmark-only：对已有集群测试）

   支持自定义&分布式测试(集群很大时，可以在每台机器上部署rally，分布式测试)

## 段合并优化

merge的操作相对较重。

优化点：

1. 降低分段产生的数量(频率)

   `index.refresh_interval`

   `indices.memory.index_buffer_size`（默认10%）

   尽量避免文档的更新

2. 降低最大分段的大小

   避免较大分段继续参与merge，节省系统资源，最终会有多个分段。

   `index.merge.policy.segments_per_tier` 默认10，越小需要越多的合并操作。

   `index.merge.policy.max_merged_segment` 默认5GB，超过次大小后，不再参与后续的合并操作。

3. force merge

   当index不再有写入操作的时候，建议将其设为read-only，进行force merge。

   force merge可以减少segment数量，同时也可以减少内存开销。减少对global_ordinals数据结构的构建，减少对fielddata的开销。

   **segment越少越好，最好可以合并成1个**，但是force merge会占用大量的网络、IO、CPU。

   如果不能在高峰期之前force merge完，就需要考虑增大最终的分段数。

   `POST my_index/_forcemerge?max_num_segments=1`

   `GET my_index/_segments`

   `GET _cat/segments/my_index?v`

## 缓存

### es中的三类缓存

1. Node Query Cache

   每一个节点有一个Node Query缓存，由该节点所有的shard共享，只缓存filter context相关内容。

   cache采用LRU算法。

   yml文件静态配置，需要设置在每个Data Node上。

   node level：`indices.queries.cache.size=10%` 默认10%，也可以指定具体的值如512M

   index level：`index.queries.cache.enabled=true` 默认为true。

   segment被合并后，缓存失效。

2. Shard Query Cache

   缓存每个分片上的查询结果。

   只会缓存设置了size=0的查询对应结果。不会缓存hits。

   会缓存aggregations和suggestions。

   采用LRU算法。整个JSON查询串作为KEY，与JSON对象的顺序有关。

   yml文件静态配置：`indices.requests.cache.size=1%` 默认1%。

   分片refresh是，缓存会失效。如果shard的数据频繁变化，该缓存效率会很差。

3. Fielddata Cache

   除了text类型，都默认采用了doc_values。节约内存。

   aggregation的global ordinals也保存在field data中。

   text类型需要打开fielddata才能聚合排序，效果不佳不要轻易使用。

   开启 `indices.fielddata.cache.size` ，避免产生GC，默认无限制。

   segment被合并后，缓存失效。

### 诊断内存状况

   ```
GET _cat/nodes?v
GET _nodes/stats/indices?pretty
GET _cat/nodes?v&h=name,queryCacheMemory,queryCacheEvictions,requestCacheMemory,requestCacheHitCount,request_cache.miss_count
GET _cat/nodes?h=name,port,segments.memory,segments.index_writer_memory,fielddata.memory_size,query_cache.memory_size,request_cache.memory_size&v
   ```

### 常见内存问题

1. segment个数过多，导致fullGC。

   现象：集群没有太多读写，但响应很慢，经过查看在持续fullGC。

   分析：查看内存使用情况，segments.memory占用很大空间

   解决：force merge

   建议：不进行写入的旧数据，设为read-only，force merge为1个segment。

2. fielddata cache过大，导致fullGC。

   现象：集群没有太多读写，但响应很慢，经过查看在持续fullGC。

   分析：fielddata.memory.size占用很大空间。同时，执行过segments merge。

   解决：将indices.fielddata.cache.size设小，重启节点，堆内存恢复正常。

   建议：fielddata cache的构建比较重，es不会主动释放，所以这个值应该设置的保守一些。如果业务确实有需要，可以增加节点扩容解决。

3. 复杂的嵌套聚合，导致fullGC

   现象：节点响应很慢，经过查看在持续fullGC。

   分析：导出dump分析，内存有大量的bucket对象，查看日志发现复杂的嵌套聚合。

   解决：优化聚合

   建议：在大量数据集上进行嵌套聚合查询，需要很大的堆内存来完成。如果业务场景确实需要，则需增加硬件扩展。为了避免这类查询影响整个集群，需设置circuit breaker和`search.max_buckets`数值。

## Circuit Breaker

es包含多种断路器，防止不合理操作引发的OOM。每个断路器可以指定内存使用的限制。

parent circuit breaker：设置所有的熔断器可以使用的内存的总量。

fielddata circuit breaker：加载fielddata所需要的内存。

request circuit breaker：防止每个请求级数据结构超过一定的内存（如聚合计算的内存）

in flight  circuit breaker：request中的断路器

accounting request circuit breaker：请求结束后不能释放的对象所占用的内存

```
// breaker统计信息
GET _nodes/stats/breaker

返回值tripped>0，说明有过熔断。
limit size 与 estimated size越接近，越可能触发熔断。
```

建议：不要触发了熔断，就盲目调大或调小参数，可能会导致集群出问题，需要具体评估再做决定。

7.x对熔断器做了很大的优化。

## 版本升级

es可以使用上一个主版本的索引。

7.x可以使用6.x的，7.x不可以使用5.x的。

但5.x可以使用2.x的。

1. rolling upgrade

   没有downtime。

2. full cluster restart

   升级期间不可用，升级更快。

## 集群运维

1. cluster reroute

   一个节点hot shard过多时，可以手动分配到特定节点。

2. exclude

   从集群中移除某个节点。

   当你想移除某个节点，或者对一个机器进行维护，同时又不想集群颜色变黄或变红。

```
   POST _cluster/settings
   {
   	"transient":{
   		"cluster.routing.allocation.exclude._ip":"your node ip"
   	}
   }
```

3. 控制allocation和recovery的速率，保证这个操作不会影响集群整体性能

   ```
   PUT _clutser/settings
   {
   	"transitent":{
   		"cluster.routing.allocation.cluster_concurrent_rebalance":2
   	}
   }

   PUT _clutser/settings
   {
   	"transitent":{
   		"cluster.routing.allocation.node_concurrent_recoveries":5
   	}
   }

   PUT _clutser/settings
   {
   	"transitent":{
   		"indices.recovery.max_bytes_per_sec":"80mb"
   	}
   }

   PUT _clutser/settings
   {
   	"transitent":{
   		"indices.recovery.concurrent_streams":6
   	}
   }
   ```

4. synced flush

   `POST _flush/synced`

   full restart一个集群的时候，通过synced flush，可以在索引上放置一个sync id，可以提高分片的recovery时间。

5. 清空节点上的缓存

   `POST _cache/clear`

   节点上出现高内存占用时，可以执行清楚缓存的操作。这个操作会影响集群的性能，但是会避免OOM。

6. 控制搜索的队列

   当搜索的响应时间过长，或看到有reject指标的增加，都可以适当增加该数值。

   ```
   PUT _cluster/settings
   {
   	"transient":{
   		"threadpool.search.queue_size":2000
   	}
   }
   ```

7. 设置各类circuit breaker，避免OOM。

## 索引管理

### open/close index

索引关闭后，无法读写，但索引数据不会被删除。

   ```
// 关闭索引
POST my_index/_close
// 索引依然存在
HEAD my_index
// 索引无法被搜索
GET my_index/_count
// 打开索引
POST my_index/_open
   ```

### shrink index

将索引的主分片数，收缩到较小的值。

使用场景：

索引保存的数据量比较小，需要重新设定主分片数。

索引从hot移动到warm后，需要降低主分片数。

使用：

会使用和源索引相同的配置创建一个新的索引，仅仅降低主分片数。

源分片数必须是目标分片数的倍数，如果是素数，目标分片数只能为1。

如果文件系统支持硬链接，会将segments硬链接到目标索引，所以性能比reindex要好。

完成后，可以删除源索引。

执行shrink api时，会先有一系列的validation，如：目标索引必须不存在/源主分片数必须大于目标主分片数/分片必须只读/所有分片必须在同一个节点上。

```
// 创建一个4个主分片的索引
PUT my_index
{
  "settings": {
    "number_of_shards": 4,
    "number_of_replicas": 0,
    "index.routing.allocation.include.box_type":"cold" //如果只有一个节点为cold，则shard在同一个节点上
  }
}

// 索引设为只读
PUT my_index/_settings
{
  "index.blocks.write":true
}

// shrink  新的索引与源索引设置一样，同时shrink时也可以做修改
POST my_source_index/_shrink/my_target_index
{
  "settings": {
    "index.number_of_replicas": 1,
    "index.number_of_shards": 1, 
    "index.codec": "best_compression" 
  },
  "aliases": {
    "my_search_indices": {}
  }
}
```

### split index

扩大主分片个数。

与shrink index类似，是个相反的操作。

不同的是，split不要求shard在同一个节点上，扩展之后，在相同的节点上相应多出一个新的分片。

```
POST my_source_index/_split/my_target_index
{
  "settings": {
    "index.number_of_shards": 2
  }
}
```

### rollover index

类似log4j记录日志的方式，索引尺寸或时间超过一定值后创建新的。

满足一个条件后，将alias指向新的索引。

一般需要与Index Lifecycle Management Policies结合使用。

如：一个索引第一天50G，5个主分片，单个分片数据量在20G以内，属于合理范围内。第二天数据量暴增，达到500G，单个分片数据量超出了20G的合理值，这个时候就需要根据规则拆分索引。

条件类型：索引存活时间、索引最大文档数、索引最大文件尺寸

1. 按照规则自动创建新索引

```
   PUT my-index-000001    // 命名规则 "^.*-/d+$"
   {
     "aliases": {
       "myindex": {}     // 必须指定一个索引
     }
   }

   POST my-index-000001/_doc    // 插入5个文档
   {
     "title":"test"
   }

   // rellover  结果会标记是否创建成功，匹配到了哪个条件，自动新建索引my-index-000002
   POST myindex/_rollover
   {
     "conditions": {               
       "max_age": "7d",            // 超过7天创建新索引
       "max_docs": 3,              // 超过3个文档，创建新索引
       "max_size": "5gb"           // 超过5gb创建新索引
     },
     "settings": {                 // 可以为新索引设置settings
       "number_of_replicas": 0
     }
   }

   GET _aliases          // 别名会自动换到新建的索引上 my-index-000002，my-index-000001不再有别名

   GET myindex/_search      // 搜索结果为空，因为my-index-000002新索引还没写入数据

   GET my-index-000002/_count   // 0
   GET my-index-000001/_count   // 5
```

2. 自定义新索引名称，并结合 is_write_index

   ```
   PUT test-index
   {
     "aliases": {
       "test": {
         "is_write_index":true          // 在多个索引拥有同一个别名时，可以指定哪个索引可以写入
       }
     }
   }

   POST test-index/_doc     // 插入5个文档
   {
     "title":"test"
   }

   POST test/_rollover/new-test    // 不符合命名规则的源索引，rollover不会自动创建新索引，需要指定新索引名称
   {
     "conditions": {
       "max_age": "7d",
       "max_docs": 3,
       "max_size": "5gb"
     }
   }

   GET _aliases     //  源索引test-index和新索引new-test同样都保留test别名，但test-index的is_write_index=false，new-test的is_write_index=true

   GET test-index/_count  // 5
   GET new-test/_count   // 0
   GET test/_search      // 可以搜到5个文档，因为两个索引都有别名

   POST test/_doc       // 会写入到test-index索引上，因为它的is_write_index=true
   {
     "title":"test"
   }
   ```

### rollup index

对数据进行处理后，重新写入，减少数据量。

## Index Life Managemet（ILM）

es6.6推出的新功能，基于x-pack base license，免费使用。

**概念**

Policy：策略，一个集群支持定义多个Policy，每个索引可以使用相同或不同的Policy。

Phase：阶段，一个索引可以处于不同的阶段，分别有Hot、warm、cold、delete四个阶段。

Action：动作，每个索引的每个阶段都可以定义一系列的动作。

<img src="/Users/sunruyu/Library/Application Support/typora-user-images/image-20210324145945374.png" alt="image-20210324145945374" style="zoom:40%;" />

**界面操作**

ILM在kibana是有图形界面的。management->elasticsearch->Index lifecycle Policies

   ```
// 设置policy检查时间，默认10min一次
PUT _cluster/settings
{
  "transient": {
    "indices.lifecycle.poll_interval":"10min"
  }
}

// 创建一个policy
PUT _ilm/policy/full_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "7d",
            "max_size": "50G"
          }
        }
      },
      "warm": {
        "min_age": "30d",
        "actions": {
          "forcemerge": {
            "max_num_segments": 1
          },
          "shrink": {
            "number_of_shards": 1
          },
          "allocate": {
            "number_of_replicas": 2
          }
        }
      },
      "cold": {
        "min_age": "60d",
        "actions": {
          "allocate": {
            "require": {
              "type": "cold"
            }
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}

// 创建index时指定使用的lifecycle
PUT test-index
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1,
    "index.lifecycle.name": "my_policy"
  }
}

// 创建index模版指定lifecycle
PUT _template/my_template
{
  "index_patterns": ["test-*"], 
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1,
    "index.lifecycle.name": "my_policy", 
    "index.lifecycle.rollover_alias": "test-alias"
  }
}

// 按照模板创建索引
PUT test-000001
{
  "aliases": {
    "test-alias":{
      "is_write_index": true 
    }
  }
}
   ```

## 集群备份

数据备份、配置备份、安全配置备份。

不应该复制data目录去备份，而是应该是使用snapshot、restore api。

snapshot是可以在集群运行时使用的，增量备份。

1. 首先要在elasticsearch.yml中注册repository，集中中的所有node都需要一致的配置。

   地址必须是备份文件的目录、或者是父目录。

   `path.repo: ["/mount/backups", "/mount/longterm_backups"]`

2. 定义一个repo

```
   PUT _snapshot/my_repo
   {
   	"type":"fs",
   	"settings":{
   		// 也可以使用相对路径my_fs_backup_location
   		"location":"/mount/backups/my_fs_backup_location",  
   		"compress":true
   	}
   }
```

3. 查看所有快照

   `GET _snapshot`

4. 创建快照

   ```
   // 创建整个集群的快照
   PUT _snapshot/my_repo/my_snapshot_1?wait_for_completion=true

   // 创建某个索引的快照
   PUT _snapshot/my_repo/my_snapshot_2?wait_for_completion=true
   {
     "indices": "index_1,index_2",
     "ignore_unavailable": true,
     "include_global_state": false
   }
   ```

5. restore快照

   ```
   // 恢复整个快照
   POST _snapshot/my_repo/my_snapshot_1/_restore

   // 恢复快照的某个索引
   POST _snapshot/my_repo/my_snapshot_1/_restore
   {
     "indices": "index_1",
     "index_settings": {
       "index.number_of_replicas": 0
     },
     "ignore_index_settings": [
       "index.refresh_interval"
     ]
   }
   ```

   

## 工具

cerebro：es集群监控工具

## 考纲

1. 安装配置
   * 根据需求，配置部署集群
   * 配置集群的节点
   * 为集群设置安全保护
   * 基于X-Pack，为集群配置RBAC
2. 索引数据
   * 根据需求，定义一个索引
   * 执行索引的index CURD
   * 定义与使用index alias
   * 定义与使用Index Template
   * 定义与使用Dynamic Template
   * 使用Reindex Api与Update By Query重新检索文档
   * 定义Ingest Pipline（包括使用painless副本）
3. 查询
   * 使用terms或phrase查询一个或多个字段
   * 使用bool query
   * 高亮查询结果
   * 对查询结果排序
   * 对查询结果分页
   * 使用scroll api
   * 使用模糊查询
   * 使用search template
   * 跨集群搜索
4. 聚合
   * metric&bucket aggregation
   * sub-aggregation
   * pipline aggregation
5. 映射与分词
   * 按需定义索引mapping
   * 按需定义analyzer
   * 为字段定义多字段类型
   * 定义和查询nested文档
   * 定义和查询parent/child文档
6. 集群管理
   * 按需将索引的分片分配到特定的节点
   * 为索引配置Shard allocation awareness & Force awareness
   * 诊断分片的问题，恢复集群的health状态
   * Backup & Restore集群或者特定的索引
   * 配置hot & warm架构的集群
   * 配置跨集群搜索

## 索引

注意：版本不同，配置和所在的位置不同，以7.2为例

插件：https://www.elastic.co/guide/en/elasticsearch/plugins/current/plugin-management.html

节点配置：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/modules-node.html#master-node  （7.11 Set up Elasticsearch）

副本与分片：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/index-modules.html   （Index modules）

cat API：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/cat.html  （7.11 REST APIs）

cluster API：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/cluster.html  （7.11 REST APIs）

document API：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/docs.html

tokenizer：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/analysis-tokenizers.html （7.11 Text analysis）

search API：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/search.html  （7.11 REST APIs）

query dsl API：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/query-dsl.html

request body search：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/search-request-body.html

uri search：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/query-dsl-query-string-query.html

query string syntax：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/query-dsl-query-string-query.html#query-string-syntax

mapping API：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/mapping.html

相关性算分：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/index-modules-similarity.html

search template：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/search-template.html

index aliases：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/indices-aliases.html

function query：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/query-dsl-function-score-query.html

suggest api：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/search-suggesters.html

highlight api：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/search-request-highlighting.html

跨集群搜索：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/modules-cross-cluster-search.html

排序：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/search-request-sort.html

并发控制：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/optimistic-concurrency-control.html

https://www.elastic.co/guide/en/elasticsearch/reference/7.2/docs-index_.html#index-versioning

聚合：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/search-aggregations.html

聚合排序、作用范围、精度：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/search-aggregations-bucket-terms-aggregation.html

最佳实践：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/how-to.html

script api：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/modules-scripting.html

ingest pipline：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/ingest.html

painless：https://www.elastic.co/guide/en/elasticsearch/painless/7.2/painless-guide.html

数据保护：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/security-settings.html

身份认证：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/setting-up-authentication.html

命令工具：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/commands.html

shard allocation filter：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/shard-allocation-filtering.html

shard allocation awareness：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/allocation-awareness.html

集群api：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/cluster.html

Date Match：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/date-math-index-names.html

配置es：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/setup.html

​				https://www.elastic.co/guide/en/elasticsearch/reference/7.2/bootstrap-checks.html（启动检测）

​				https://www.elastic.co/guide/en/elasticsearch/reference/7.2/important-settings.html

​				https://www.elastic.co/guide/en/elasticsearch/reference/7.2/system-config.html

集群API设定：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/cluster-update-settings.html

task：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/tasks.html

slow log：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/index-modules-slowlog.html

缓存与断路器：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/modules-indices.html

生命周期管理：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/index-lifecycle-management.html

集群备份：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/modules-snapshots.html（7.11 Snapshot and restore。api不太一样）

集群升级：https://www.elastic.co/guide/en/elasticsearch/reference/7.2/setup-upgrade.html

x-pack：https://www.elastic.co/guide/en/x-pack/current/index.html

apm：https://www.elastic.co/guide/en/apm/get-started/current/index.html

