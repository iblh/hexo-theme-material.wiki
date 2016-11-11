Read the Docs & Introduction at [Material Theme](https://material.vss.im)

阅读文档和介绍在 [Material Theme](https://material.vss.im)

---

## 主题使用者配置

### 注册

打开 LeanCloud 官网，进入[注册页面](https://leancloud.cn/login.html#/signup)注册。完成邮箱激活后，点击头像，进入控制台页面，如下：

![](https://qiniu.viosey.com/img/leancloud-config-1.png)

### 创建新应用
创建一个新应用 (默认类型为JavaScript SDK)，点击应用进入；

创建名称为 `Counter` 的 Class
注意：`ACL 权限` 必须为 `无限制` 
![](https://qiniu.viosey.com/img/leancloud-config-2.png)
![](https://qiniu.viosey.com/img/leancloud-config-3.png)

### 修改配置文件
编辑 `主题配置文件` ，修改 `leancloud` 条目
将 `enable` 改为 `true`，再填入 `app_id` 与 `app_key`。
>在 `应用->设置->应用 Key` 可看到 `APP ID` 与 `APP Key`，

### Web 安全性
为了保证应用的统计计数功能仅应用于自己的博客系统，你可以在 `应用->设置->安全中心` 的Web安全域名中加入自己的博客域名，以保证数据的调用安全。