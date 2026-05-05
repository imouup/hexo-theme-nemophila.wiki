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

## 安装依赖
### 必要依赖
首先移除hexo默认的Markdown 渲染器插件，改用支持katex的hexo-renderer-markdown-it-plus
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

