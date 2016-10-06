In Hexo, there are usually have two configuration files, one is in the site root directory `_config.yml`; the other is in the theme directory `_config.yml`. For convenience of description, in the following instructions, the former is referred to as a **Site Profile**, an latter is called a **Theme Profile**.

## Install

Hexo installation of the theme is very simple, just put the theme file in the site directory `themes` directory, and then modify the configuration file. Specific to the Material, the installation steps are as follows.

### Download the Material theme
> You can select Clone or [Stable Release Version] (https://github.com/viosey/hexo-theme-material/releases).

In order to facilitate the subsequent update, we recommend the use of cloning. The cloning command is as follows:

```shell
$ cd your-hexo-site
$ git clone https://github.com/viosey/hexo-theme-material.git
```

### Enable the Material theme

After the cloning is complete, modify the theme folder name, change it to 'material'.

Then open the **Site Profile**, find the `theme` field, and change its value to `material`.
>Folder names can be freely modified, just make sure the `theme` field corresponds to it.

Find the `_config.yml.example` file under the theme folder and remove the `.example` suffix.

Run `hexo s --debug` and go to `http://localhost: 4000` to make sure the site is running properly.

## Theme settings

### Language

Edit the **Site Profile** and set `language` to the language you want. 
Available languages are:

- English (en)
- Simplified Chinese (zh-CN)
- Traditional Chinese (zh-TW)
- Spanish (es)
- Japanese (ja)

>For example: Select Traditional Chinese, the configuration is:
>
>```Yml
Language: en-US
```


### URL

Edit **site configuration file**, `url` fill in the main domain name, `root` fill in the subdirectory / root domain name

>For example: The domain name of the site is `http://example.com/hexo`:
>
>```Yml
url: http://example.com
root: / hexo
```

If your site is not running in a subdirectory, `root` is filled `/`.



### Author name

Edit **Site Profile**, set `author` to your nickname.


### Site Description Settings

Edit the **Site Profile** and set the 'description` field to your site description. The site description can be a signature you like :)


## Third Party Services

### Duoshuo

To use [Duoshuo comments](https://duoshuo.com/), simply fill in the comment: use: `field in the **Theme Profile** and set the value to `"duoshuo"`.
And then in the `comment: shortname:` fill in your multi-shortname Note that here is the `shortname` is not your Duoshuo  login id, it is your Duoshuo second-level domain removed `.duoshuo.com` part

>For example: Duoshuo second-domain `example.duoshuo.com`
>
>```Yml
>shortname: example


### Leancloud

[Wiki - Set up Leancloud view statistics](https://github.com/viosey/hexo-theme-material/wiki/%E8%AE%BE%E7%BD%AE-Leancloud-%E6%B5%8F%E8%A7%88%E6%AC%A1%E6%95%B0%E7%BB%9F%E8%AE%A1)

### Busuanzi

To use the [Busuanzi](http://busuanzi.ibruce.info/) View statistics, simply set the value of `busuanzi: enable:` to `true` in the **Theme Profile**.

Among configuration:
- `all_site_uv` use for count the number of unique visitors to your site, click on the `3 dots button' in the' blog_info` section (on the top right side of the homepage) to see the statistics in the drop down menu.

- `post_pv` use for count the number of page views per article, in the article page click on the `share button` in the drop-down menu to see.

- `busuanzi_pure_mini_js` Call the Busuanzi statistics js file, you can put the file into your CDN and then modify the value.

------------------