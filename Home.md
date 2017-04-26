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

安装 `php artisan wechat:install`


单独运行数据填充:
`php artisan db:seed --class="\Encore\Admin\Seeder\AdminTablesSeeder"`

### 配置数据库
```
        'wechat_public'=>[
            'driver' => 'pgsql',
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '5432'),
            'database' => env('WECAHT_DB_DATABASE', 'forge'),
            'username' => env('DB_USERNAME', 'forge'),
            'password' => env('DB_PASSWORD', ''),
            'charset' => 'utf8',
            'prefix' => '',
            'schema' => 'public',
            'sslmode' => 'prefer',
        ]
```

## 使用
之后库的使用文档大部分可以参考[原库文档](http://z-song.github.io/laravel-admin/#/zh/installation.md)

如果要使用大数据报表导出,还需执行:
```
php artisan queue:failed-table
php artisan migrate
```

在原库的基础上增加了如下功能:(这些功能都可选择是否使用)
* 自动校验权限
* 自动根据账户用户的权限生成菜单
* 支持多级权限
* 支持多主体和多级主体
* 支持按照主体分配功能
* 支持大数据报表导出

### 报表导出
使用excel报表导出,需要引入第三方库.请参考文档安装.
[Laravel-Excel](https://github.com/Maatwebsite/Laravel-Excel)

#### 大数据报表导出
使用队列任务,后台导出到服务器,然后通知用户下载.
导出带bom的utf-8格式的csv文件.



