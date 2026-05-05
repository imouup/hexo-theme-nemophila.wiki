以下是配置文件示例

## Hexo配置文件
```
# Hexo Configuration
## Docs: https://hexo.io/docs/configuration.html
## Source: https://github.com/hexojs/hexo/

# Site
title:  'Nemophila | blog of 一之濑亚子 いちのせあこ'
subtitle: ''
description: 
keywords:
author: izNyaku
language: zh-cn
nickname: "一之濑亚子"
timezone: ''

# URL
## Set your site url here. For example, if you use GitHub Page, set url as 'https://username.github.io/project'
url: https://nyaku.moe
root: /
permalink: :year/:month/:day/:title/
permalink_defaults:
pretty_urls:
  trailing_index: true # Set to false to remove trailing 'index.html' from permalinks
  trailing_html: true # Set to false to remove trailing '.html' from permalinks

# Directory
source_dir: source
public_dir: public
tag_dir: tags
archive_dir: archives
category_dir: categories
code_dir: downloads/code
i18n_dir: :lang
skip_render:

# Writing
new_post_name: :title.md # File name of new posts
default_layout: post
titlecase: false # Transform title into titlecase
external_link:
  enable: true # Open external links in new tab
  field: site # Apply to the whole site
  exclude: ''
filename_case: 0
render_drafts: false
post_asset_folder: false
relative_link: false
future: true
syntax_highlighter: highlight.js
highlight:
  line_number: true
  auto_detect: false
  tab_replace: ''
  wrap: true
  hljs: false
prismjs:
  preprocess: true
  line_number: true
  tab_replace: ''

# Home page setting
# path: Root path for your blogs index page. (default = '')
# per_page: Posts displayed per page. (0 = disable pagination)
# order_by: Posts order. (Order by date descending by default)
index_generator:
  path: ''
  per_page: 10
  order_by: -date

# Category & Tag
default_category: uncategorized
category_map:
tag_map:

# Metadata elements
## https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta
meta_generator: true

# Date / Time format
## Hexo uses Moment.js to parse and display date
## You can customize the date format as defined in
## http://momentjs.com/docs/#/displaying/format/
date_format: YYYY-MM-DD
time_format: HH:mm:ss
## updated_option supports 'mtime', 'date', 'empty'
updated_option: 'mtime'

# Pagination
## Set per_page to 0 to disable pagination
per_page: 10
pagination_dir: page

# Include / Exclude file(s)
## include:/exclude: options only apply to the 'source/' folder
include:
exclude:
ignore:

# Extensions
## Plugins: https://hexo.io/plugins/
## Themes: https://hexo.io/themes/
theme: Nemophila

# Deployment
## Docs: https://hexo.io/docs/deployment.html
deploy:
  type: 'git'
  repo: git@github.com:xxx/xxx.github.io.git
  branch: main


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

## 主题配置文件
```
title: Nemophila

# Nav bar
menu:
  首页:
    path: /
    icon: ico/navbar/home.svg
    submenu: false
  归档:
    path: 
    icon: ico/navbar/archive.svg
    submenu: 
      '技术': {path: /categories/tech/ ,type: page, icon: 'far fa-lightbulb'}
      '杂谈': {path: /categories/talk/ ,type: page, icon: 'fas fa-pen'}
      '笔记': {path: /categories/note/ ,type: page, icon: 'far fa-note-sticky'}
  Lists:
    path: 
    icon: ico/navbar/list.svg
    submenu: 
      '番组': {path: /bangumis/ ,type: page, icon: 'fas fa-tv'}
      '音乐': {path: /music/ ,type: page, icon: 'far fa-headphones'}
      #'书架': {path: /lists/books/ ,type: page, icon: 'far fa-bookmark'}
  Friends: 
    path: /friends/
    icon: ico/navbar/heart.svg
    submenu: false
  留言板: 
    path: /word-to-me
    icon: ico/navbar/word-to-me.svg
    submenu: false
  Project:
    path: 
    icon: ico/navbar/coffee.svg
    submenu: 
      'Nemophila': {path: https://github.com/imouup/hexo-theme-nemophila ,type: link}

rss:
    path: /atom.xml
    icon: ico/navbar/rss.svg

contact:
  'Github': {uid: 'xxxxx',path: 'https://github.com/xxxxx' ,icon: '/ico/contact/github.svg'}
  'Twitter': {uid: '@xxxxx',path: 'https://x.com/xxxxx' ,icon: '/ico/contact/twitter.svg'}
  'Bilibili': {uid: 'xxxxx' ,path: 'https://space.bilibili.com/xxxxx' ,icon: '/ico/contact/bilibili.svg'}
  'Email': {uid: 'xxxxxx@outlook.com' ,path: 'mailto:xxxxxx@outlook.com', icon: far fa-envelope}

aboutme:
  path: /about/
  avatar: images/avatar.jpg

tweet:
  enable: true
  api: 'https://xxxxx.xxxxx.moe/tweet'

banner: "images/banner_sky.jpg"

lazyload:
  enable: true
  loading_img: /images/yachiyo_loading2_640.webp

# Content
excerpt_link: Read More
fancybox: true

icp_license: 
  icp_license_link: "https://icp.gov.moe/?keyword=xxxxx"
  text: "萌ICP备xxxxx号"

back_to_top_img: images/yachiyo.PNG 

cclicense:
  enable: true
  type: "知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议"  # 说明文字，例如：知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议
  url: "https://creativecommons.org/licenses/by-nc-sa/4.0/"  # 许可证链接，例如：https://creativecommons.org/licenses/by-nc-sa/4.0/


waline:
  enable: true
  serverURL: 'https://waline.xxxxx.moe/' 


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