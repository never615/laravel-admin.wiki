Welcome to the laravel-admin wiki!

### 安装:
在composer.json中添加
```
    "repositories": [
        {
            "type": "vcs",
            "url": "git@github.com:never615/laravel-admin.git"
        }
    ]
```
然后执行
`composer require encore/laravel-admin:dev-custom/1.4`
即可引入.

## 使用
之后库的使用文档大部分可以参考[原库文档](http://z-song.github.io/laravel-admin/#/zh/installation.md)

在原库的基础上增加了如下功能:
* 自动校验权限
* 自动根据账户用户的权限生成菜单
* 支持多级权限
* 支持多主体和多级主体

### 报表导出
使用excel报表导出,需要引入第三方库.请参考文档安装.
[Laravel-Excel](https://github.com/Maatwebsite/Laravel-Excel)
