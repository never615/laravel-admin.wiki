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

* 文件系统配置
```
        'admin' => [
            'driver' => 'local',
            'root' => storage_path('app/public'),
            'url' => env('APP_ URL').'/storage',
            'visibility' => 'public',
        ],
```

## 使用
之后库的使用文档大部分可以参考[原库文档](http://z-song.github.io/laravel-admin/#/zh/installation.md)

在原库的基础上增加了如下功能:(这些功能都可选择是否使用)
* 自动校验权限
* 自动根据账户用户的权限生成菜单
* 支持多级权限
* 支持多主体和多级主体
* 支持按照主体分配功能

### 报表导出
使用excel报表导出,需要引入第三方库.请参考文档安装.
[Laravel-Excel](https://github.com/Maatwebsite/Laravel-Excel)

使用chunk查询,支持大数据导出.原库只支持csv,并且是把所有要导出的数据读取到内存中.支持导出的数据量小.
使用上继承`ExcelExporter`实现customData,用来自定义处理数据.

但是当数据量太大的时候,会超时,还需要设置nginx和php.建议当数据量太大的时候,直接进入后台任务导出报表,导出成功后通知用户下载.
