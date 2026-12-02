# egern-modules

给 Egern 用的 Surge 模块。Egern 可以直接安装 `.sgmodule`。

## 两步路去广告

拦截 `*.2bulu.com` 路径里含 `splash`、`advert`、`popup`、`banner` 的请求，不区分大小写，返回空 body 的 404。需要已经打开 HTTPS 解密，并信任 Egern 自己的 CA。

```
https://raw.githubusercontent.com/ZedRover/egern-modules/main/2bulu-ads.sgmodule
```
