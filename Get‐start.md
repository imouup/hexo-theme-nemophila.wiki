## 安装主题

进入Hexo的 `themes` 目录
```
git clone https://github.com/imouup/hexo-theme-nemophila.git
```

## 修改配置文件

1. 修改hexo配置文件的 `theme` 字段为 `hexo-theme-nemophila`
2. 在hexo配置文件中新增`nickname`字段

示例：
```
nickname: "一之濑亚子"
```

3. 在hexo配置文件最下方新增以下内容
```
# Generate content.json for search and other use
jsonContent:
  meta: true
  drafts: false
  file: content.json
  keywords: undefined
  dateFormat: 'YYYY-MM-DD'
  pages:
    title: true
    slug: true
    date: true
    updated: true
    comments: true
    path: true
    link: true
    permalink: true
    excerpt: true
    keywords: false
    text: true
    raw: false
    content: false
    author: true
    cover: true
  posts:
    title: true
    slug: true
    date: true
    updated: true
    comments: true
    path: true
    link: true
    permalink: true
    excerpt: true
    keywords: false
    text: true
    raw: false
    content: false
    author: true
    categories: true
    tags: true
    cover: true
```

若需要使用番组功能，请在hexo配置文件最下方另外新增以下内容，配置方式参考[hexo-bilibili-bangumi](https://github.com/HCLonely/hexo-bilibili-bangumi)
```
# hexo-bilibili-bangumi settings
bangumi: # 追番设置
  enable: true
  source: bgm
  path:
  vmid: xxxxxx
  title: '不完整の追番列表'
  quote: '生命不息，追番不止！'
  show: 1
  lazyload: true
  loading:
  showMyComment: true
  pagination: true
  metaColor:
  color:
  webp:
  progress:
  extraOrder:
 # proxy:
 #   host: '代理host'
 #   port: '代理端口'
  extra_options:
    key: value
cinema: # 追剧设置
  enable: false
  path:
  vmid:
  title: '追剧列表'
  quote: '生命不息，追剧不止！'
  show: 1
  lazyload: true
  loading:
  metaColor:
  color:
  webp:
  progress:
  extraOrder:
  extra_options:
    key: value
```

4.在主题配置文件最下方新增以下内容
```
# markdown parser
markdown_it_plus:
  render:
    html: true
    xhtmlOut: false
    breaks: true
    linkify: true
    typographer: true
    quotes: '“”‘’'
  plugins:
    - plugin:
        name: markdown-it-katex
        enable: true
    - plugin:
        name: markdown-it-mark
        enable: true

# rss
feed:
  type: atom           
  path: atom.xml       
  limit: 0           
  hub:                 # PubSubHubbub协议中心
  content: true        # 是否在RS 中包含文章全文
  content_limit: 140   # 摘要的字符限制
  content_limit_delim: ' ' 
  order_by: -date      # 按日期倒序
  icon: ico/Nemo.svg       # 自定义Feed图标
  autodiscovery: true  
```

完整配置文件示例可参考[配置文件](https://github.com/imouup/hexo-theme-nemophila/wiki/Config)一节


## 安装依赖
### 必要依赖
首先移除hexo默认的Markdown 渲染器插件，改用支持katex的hexo-renderer-markdown-it-plus；
同时安装aplayer, json-content, feed等必要依赖
```
npm remove hexo-renderer-marked || true

npm install \
  aplayer \
  hexo-generator-feed \
  hexo-generator-json-content \
  hexo-renderer-ejs \
  hexo-renderer-markdown-it-plus \
  hexo-renderer-stylus \
  hexo-tag-dplayer \
  hexo-tag-embed
```
### 番组支持
```
npm install \
  hexo-bilibili-bangumi
```

