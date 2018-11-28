* [Simple](https://github.com/ker0x/fcm/wiki/Notifications#simple)
* [Android](https://github.com/ker0x/fcm/wiki/Notifications#android)
* [Apns](https://github.com/ker0x/fcm/wiki/Notifications#apns)
* [Webpush](https://github.com/ker0x/fcm/wiki/Notifications#webpusg)

## Simple

```php
use Kerox\Fcm\Model\Message\Notification;

$notification = new Notification('My notification title');
$notification->setBody('My notification body');
```

## Android

```php
use Kerox\Fcm\Model\Message\Android;
use Kerox\Fcm\Model\Message\Notification\AndroidNotification;

$android = new Android();
$android->setCollapseKey('collapse_key')
    ->setPriority(Android::PRIORITY_NORMAL)
    ->setTtl('3.000000001s')
    ->setRestrictedPackageName('fcm')
    ->setData(['story_id' => 'story_12345'])
    ->setNotification(
        (new AndroidNotification)
            ->setTitle('New Breaking')
            ->setBody('Check out the Top Story')
            ->setIcon('icon')
            ->setColor('#FFFFFF')
            ->setSound('sound')
            ->setTag('tag')
            ->setClickAction('TOP_STORY_ACTIVITY')
            ->setBodyLocKey('body_loc_key')
            ->setBodyLocArgs('body_loc_args')
            ->setTitleLocKey('title_loc_key')
            ->setTitleLocArgs('title_loc_args')
    );
```

## Apns

```php
use Kerox\Fcm\Model\Message\Apns;
use Kerox\Fcm\Model\Message\ Notification\ApnsNotification;
use Kerox\Fcm\Model\Message\ Notification\ApnsNotification\Alert;

$apns = new Apns();
$apns->setHeaders([
    'name' => 'wrench',
    'mass' => '1.3kg',
    'count' => '3',
])
->setPayload(
    (new ApnsNotification())
        ->setAlert(
            (new Alert())
                ->setTitle('New Breaking')
                ->setBody('Check out the Top Story')
                ->setTitleLocKey('title-loc-key')
                ->setTitleLocArgs(['title-loc-args'])
                ->setActionLocKey('action-loc-key')
                ->setLocKey('loc-key')
                ->setLocArgs(['loc-args'])
                ->setLaunchImage('launch-image.jpg')
        )
        ->setBadge(true)
        ->setSound('sound')
        ->setContentAvailable(true)
        ->setCategory('category')
        ->setThreadId('thread-id')
);
```

## Webpush

```php
use Kerox\Fcm\Model\Message\Webpush;
use Kerox\Fcm\Model\Message\ Notification\WebpushNotification;

$webpush = new Webpush();
$webpush->setHeaders([
    'name' => 'wrench',
    'mass' => '1.3kg',
    'count' => '3',
])
->setData([
    'name' => 'wrench',
    'mass' => '1.3kg',
    'count' => '3',
])
->setNotification(
    (new WebpushNotification())
        ->setTitle('New Breaking')
        ->setBody('Check out the Top Story')
        ->setPermission(WebpushNotification::PERMISSION_GRANTED)
        ->setActions([
            'action 1'
        ])
        ->setBadge('https://example.com/badge')
        ->setData([
            'name' => 'wrench',
            'mass' => '1.3kg',
            'count' => '3',
        ])
        ->setDir(WebpushNotification::DIR_LTR)
        ->setLang('fr-FR')
        ->setTag('tag')
        ->setIcon('https://example.com/icon')
        ->setImage('https://example.com/image')
        ->setRenotify(true)
        ->setRequireInteraction(true)
        ->setSilent(true)
        ->setTimestamp(new \DateTime('2018-08-16 00:00:00'))
        ->setVibrate([300, 200, 300])
        ->setSticky(true)
)
->setFcmOptions([
    'link' => 'https://example.com',
]);
```