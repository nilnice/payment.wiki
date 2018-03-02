## 支付宝支付参数配置

```bash
<?php

return [
    'alipay' => [
        // 应用 ID
        'app_id'      => '',

        // 同步通知地址
        'return_url'  => 'http(s)://xxx.xxx.xxx/path/to/alireturn.php',

        // 异步通知地址
        'notify_url'  => 'http(s)://xxx.xxx.xxx/path/to/alinotify.php',

        // 支付宝公钥
        'public_key'  => '',

        // 商户私钥
        'private_key' => '',

        // 日志
        'log'         => [
            'file'  => './logs/alipay.log',
            'level' => 'debug',
        ],

        // 运行环境（正式环境：pro、沙箱环境：dev）
        'env'         => 'pro',
    ],
];
```

## 微信支付参数配置

```bash
<?php

return [];
```