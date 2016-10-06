在 Hexo 中，通常有两份配置文件，一个是站点根目录下的 `_config.yml`；另外一个是主题目录下的 `_config.yml`。为了描述方便，在以下说明中，将前者称为 **站点配置文件**，后者称为 **主题配置文件**。

## 安装

Hexo 安装主题的方式非常简单，只需要将主题文件放置于站点目录的 `themes` 目录下，然后修改下配置文件即可。具体到 Material 来说，安装步骤如下。

### 下载 Material 主题
> 可以选择 克隆 或者 [稳定的发布版本](https://github.com/viosey/hexo-theme-material/releases)。

为了方便之后的更新，建议使用克隆的方式。克隆命令如下：

```shell
$ cd your-hexo-site
$ git clone https://github.com/viosey/hexo-theme-material.git
```

### 启用 Material 主题

克隆完成后，打开 **站点配置文件**，找到 `theme` 字段，并将其值更改为 `material`。

然后找到主题文件夹下面的 `_config.yml.example` 文件，删除 `.example` 后缀。

运行 `hexo s --debug`，并访问 `http://localhost:4000`，确保站点正确运行。

## 主题设定

### 语言

编辑 **站点配置文件**，将 `language` 设置成你所需要的语言。可用的语言如下：

- English (en)
- 简体中文 (zh-CN)
- 繁體中文 (zh-TW)
- Spanish (es)
- 日本語 (ja)

>例如：选用繁體中文，则配置为：
>
>```yml
language: zh-TW
```


### URL

编辑 **站点配置文件**，`url` 填写主域名，`root` 填写 子目录/根域名

>例如：站点域名为 `http://example.com/hexo`：
>
>```yml
url: http://example.com
root: /hexo
```

若你的站点没有运行在子目录中，则 `root` 填写为 `/`。


### 作者名称

编辑 **站点配置文件**，设置 `author` 为你的昵称。


### 站点描述设置

编辑 **站点配置文件**，设置 `description` 字段为你的站点描述。站点描述可以是你喜欢的一句签名:)


## 第三方服务

### 多说

使用多说评论，仅需在 **主题配置文件** 中填写 `comment: use: ` 字段，值设置为 `"duoshuo"`。
然后在 `comment: shortname: ` 填入你的多说 shortname 需要注意的是此处的 `shortname` 不是你的多说登录的 id，是你的多说二级域名去掉 `.duoshuo.com` 部分, \

>例如：多说域名 `example.duoshuo.com`
>
>```yml
>shortname: example


### Leancloud

[Wiki - 设置 Leancloud 浏览次数统计](https://github.com/viosey/hexo-theme-material/wiki/%E8%AE%BE%E7%BD%AE-Leancloud-%E6%B5%8F%E8%A7%88%E6%AC%A1%E6%95%B0%E7%BB%9F%E8%AE%A1)

### 不蒜子

使用 不蒜子 浏览次数统计，仅需在 **主题配置文件** 中将 `busuanzi: enable: ` 的值设置为 `true`。

其中：

- `all_site_uv` 可统计全站的独立访客人数，点击 `blog_info` 板块（首页顶部右侧）中的 `三点按钮` 即可在下拉菜单中看到。

- `post_pv` 统计每篇文章的页面浏览次数，在文章页 点击 `分享按钮` 即可在下拉菜单中看到。

- `busuanzi_pure_mini_js` 调用不蒜子统计 js 文件，可将改文件放到自己的 CDN 然后修改值。

------------------

[主题配置参考]()