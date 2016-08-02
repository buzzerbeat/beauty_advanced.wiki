# API接口说明

## 注：
* [REST]表示接口为RESTful风格接口
* [AUTH]表示Header需要传Authorization
* 带*参数表示可选参数

* 示例：

    <pre><code>Authorization:Bearer [token]</code></pre>


## 图集列表接口[REST][GET]
<pre><code>/album</code></pre>
参数：
+ *tagId : tagSid
+ *expand : images,randomImage,relations,tag

返回：
<pre><code>[
    {
        "sid":图集sid
        "album_name":图集名
        "album_desc":图集描述
        "category":类别名
        "cover_img":封面图
        "is_review":0
        "imageNum":50
    },
]</code></pre>

## 用户fav图集列表[AUTH][GET]
<pre><code>/album/fav-list</code></pre>

返回：
<pre><code>[
    {
        "sid": 图集sid,
        "album_name": 图集名称,
        "album_desc": 图集描述,
        "category": 图集分类,
        "cover_img": 封面图,
        "is_review": 0,
        "imageNum": 图片数
    },
]</code></pre>

## 用户like图集列表[AUTH][GET]
<pre><code>/album/like-list</code></pre>

返回：
<pre><code>[
    {
        "sid": 图集sid,
        "album_name": 图集名称,
        "album_desc": 图集描述,
        "category": 图集分类,
        "cover_img": 封面图,
        "is_review": 0,
        "imageNum": 图片数
    },
]</code></pre>


## 用户增加like图集接口[AUTH][POST]
<pre><code>/album/like</code></pre>

参数：
+ sid : 图集sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</code></pre>


## 用户增加fav图集接口[AUTH][POST]
<pre><code>/album/fav</code></pre>

参数：
+ sid : 图集sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</code></pre>

## 用户顶图片接口[AUTH][POST]
<pre><code>/album/dig-image</code></pre>

参数：
+ sid : 图片sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</code></pre>

## 用户踩图片接口[AUTH][POST]
<pre><code>/album/bury-image</code></pre>

参数：
+ sid : 图片sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</code></pre>

## 标签列表接口[REST][GET]
<pre><code>/tag</code></pre>

参数：
+ *expand : subTags

返回值
<pre><code>[
    {
        "sid":标签sid，
        "name":标签name
    }
]</code></pre>