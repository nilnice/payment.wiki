## 支付宝 `App` 支付

```php
<?php

<?php

require __DIR__ . '/../vendor/autoload.php';

$config = require __DIR__ . '/config.php';
$config = $config['alipay'];
$action = $_REQUEST['action'] ?? 'pay';

if ($action === 'pay') {
    $order = [
        'out_trade_no' => time(),
        'total_amount' => 0.01,
        'subject'      => '这是一个测试订单',
    ];
    $alipay = new \Nilnice\Payment\Alipay($config);

    /** @var \Symfony\Component\HttpFoundation\Response $object */
    $object = $alipay->app($order);
    if ($object->getStatusCode() === 200) {
        $object->send();
    }
}
```

## 支付宝 `Web` 支付

```php
<?php

require __DIR__ . '/../vendor/autoload.php';

$config = require __DIR__ . '/config.php';
$config = $config['alipay'];
$action = $_REQUEST['action'] ?? 'pay';
$alipay = new \Nilnice\Payment\Alipay($config);

if ($action === 'pay') {
    $order = [
        'out_trade_no' => time(),
        'total_amount' => 0.01,
        'subject'      => '测试订单 - ' . random_int(100, 999),
    ];

    /** @var \Symfony\Component\HttpFoundation\Response $object */
    $object = $alipay->web($order);
    if ($object->getStatusCode() === 200) {
        $object->send();
    }
} elseif ($action === 'query') {
    $order = 'order_id';
    $object = $alipay->query($order);
    dd($object);
} elseif ($action === 'close') {
    $order = 'order_id';
    $object = $alipay->close($order);
    dd($object);
} elseif ($action === 'cancel') {
    $order = 'order_id';
    $object = $alipay->cancel($order);
    dd($object);
} elseif ($action === 'refund') {
    $order = ['out_trade_no' => 'order_id', 'refund_amount' => '0.01'];
    $object = $alipay->refund($order);
    dd($object);
}
```

## 支付宝 `Wap` 支付

## 支付宝 `Scan` 支付