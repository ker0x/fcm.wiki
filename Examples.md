## Sending a message

```php
use Kerox\Fcm\Fcm;
use Kerox\Fcm\Model\Message;
use Kerox\Fcm\Model\Notification\Notification;
use Kerox\Fcm\Model\Target\Token;

$fcm = new Fcm('<oauth_token>', '<project_id>');

// Create the message
$message = new Message(
    notification: new Notification(
        title: 'Hello World',
        body: 'My awesome Hello World!'
    ),
    target: new Token('token'),
    data: [
        'story_id' => 'story_12345',
    ],
)

// Send the message and get the response
$response = $fcm->send()->message($message);
```

## Sending a topic message

```php
use Kerox\Fcm\Fcm;
use Kerox\Fcm\Model\Message;
use Kerox\Fcm\Model\Notification\Notification;
use Kerox\Fcm\Model\Target\Topic;

$fcm = new Fcm('<oauth_token>', '<project_id>');

// Create the message
$message = new Message(
    notification: new Notification(
        title: 'Hello World',
        body: 'My awesome Hello World!'
    ),
    target: new Topic('TopicA'),
    data: [
        'story_id' => 'story_12345',
    ],
)

// Send the message and get the response
$response = $fcm->send()->message($message);
```

## Sending a complete message with conditions

```php
use Kerox\Fcm\Enum\AndroidMessagePriority;
use Kerox\Fcm\Enum\Direction;
use Kerox\Fcm\Enum\NotificationPriority;
use Kerox\Fcm\Enum\Permission;
use Kerox\Fcm\Enum\Visibility;
use Kerox\Fcm\Model\Config\AndroidConfig;
use Kerox\Fcm\Model\Config\ApnsConfig;
use Kerox\Fcm\Model\Config\WebpushConfig;
use Kerox\Fcm\Model\Message;
use Kerox\Fcm\Model\Notification\AndroidNotification;
use Kerox\Fcm\Model\Notification\AndroidNotification\Color;
use Kerox\Fcm\Model\Notification\AndroidNotification\LightSettings;
use Kerox\Fcm\Model\Notification\ApnsNotification;
use Kerox\Fcm\Model\Notification\ApnsNotification\Alert;
use Kerox\Fcm\Model\Notification\ApnsNotification\Sound;
use Kerox\Fcm\Model\Notification\Notification;
use Kerox\Fcm\Model\Notification\WebpushNotification;
use Kerox\Fcm\Model\Option\AndroidFcmOptions;
use Kerox\Fcm\Model\Option\ApnsFcmOptions;
use Kerox\Fcm\Model\Option\FcmOptions;
use Kerox\Fcm\Model\Option\WebpushFcmOptions;
use Kerox\Fcm\Model\Target\Condition;

$fcm = new Fcm('<oauth_token>', '<project_id>');

// Create the message
$message = new Message(
    notification: new Notification(
        title: 'Breaking News',
        body: 'New news story available.'
    ),
    target: Condition::and('TopicA', fn () => Condition::or('TopicB', 'TopicC')),
    data: [
        'story_id' => 'story_12345',
    ],
    android: new AndroidConfig(
        collapseKey: 'collapse_key',
        priority: AndroidMessagePriority::Normal,
        ttl: '3.000000001s',
        restrictedPackageName: 'fcm',
        data: [
            'story_id' => 'story_12345',
        ],
        notification: new AndroidNotification(
            title: 'New Breaking',
            body: 'Check out the Top Story',
            icon: 'icon',
            color: '#FFFFFF',
            sound: 'sound',
            tag: 'tag',
            clickAction: 'TOP_STORY_ACTIVITY',
            titleLocKey: 'title_loc_key',
            titleLocArgs: ['title_loc_args'],
            bodyLocKey: 'body_loc_key',
            bodyLocArgs: ['body_loc_args'],
            channelId: '1234',
            ticker: 'ticker',
            sticky: true,
            eventTime: '2022-10-12T19:00:00.012345678Z',
            localOnly: true,
            notificationPriority: NotificationPriority::High,
            defaultSound: true,
            defaultVibrateTimings: true,
            defaultLightSettings: true,
            vibrateTimings: [
                '1.0s',
                '1.5s',
                '2.0s',
                '2.5s',
                '3.0s',
                '3.5s',
            ],
            visibility: Visibility::Public,
            notificationCount: 1,
            lightSettings: new LightSettings(
                color: new Color(0.1, 0.2, 0.3, 0.4),
                lightOnDuration: '3.5s',
                lightOffDuration: '3.5s'
            ),
            image: 'https://example.com/image.jpg',
        ),
        fcmOptions: new AndroidFcmOptions('android'),
        directBootOk: true,
    ),
    webpush: new WebpushConfig(
        headers: [
            'Urgency' => 'high',
        ],
        data: [
            'name' => 'wrench',
            'mass' => '1.3kg',
            'count' => '3',
        ],
        notification: new WebpushNotification(
            permission: Permission::Granted,
            maxActions: 1,
            actions: [
                [
                    'title' => 'title',
                    'action' => 'action',
                    'icon' => 'icon',
                ],
            ],
            badge: 'https://example.com/badge',
            body: 'Check out the Top Story',
            data: [
                'name' => 'wrench',
                'mass' => '1.3kg',
                'count' => '3',
            ],
            direction: Direction::Ltr,
            lang: 'fr-FR',
            tag: 'tag',
            icon: 'https://example.com/icon',
            image: 'https://example.com/image',
            renotify: true,
            requireInteraction: true,
            silent: true,
            timestamp: 1684478064,
            title: 'New Breaking',
            vibrate: [
                300,
                200,
                300,
            ],
        ),
        fcmOptions: new WebpushFcmOptions(
            analyticsLabel: 'webpush',
            link: 'https://example.com',
        )
    ),
    apns: new ApnsConfig(
        notification: new ApnsNotification(
            alert: new Alert(
                title: 'Breaking News',
                subtitle: 'Unbelievable',
                body: 'Check out the Top Story',
                launchImage: 'launch-image.jpg',
                titleLocKey: 'title-loc-key',
                titleLocArgs: [
                    'title-loc-args',
                ],
                subtitleLocKey: 'subtitle-loc-key',
                subtitleLocArgs: [
                    'subtitle-loc-args',
                ],
                locKey: 'loc-key',
                locArgs: [
                    'loc-args',
                ],
            ),
            badge: 2,
            sound: new Sound(
                critical: 1, name: Sound::DEFAULT_NAME,
                volume: 0.5,
            ),
            threadId: 'thread-id',
            category: 'category',
            contentAvailable: 1,
            mutableContent: 1,
            targetContentId: 'target-content-id',
            interruptionLevel: 'interruption-level',
            relevanceScore: 1,
            filterCriteria: 'filter-criteria',
            staleDate: 1,
            contentState: 'content-state',
            timestamp: 1684478064,
            events: 'events',
        ),
        headers: [
            'apns-priority' => '5',
        ],
        fcmOptions: new ApnsFcmOptions(
            analyticsLabel: 'apns',
            image: 'https://example.com/image.jpg',
        )
    ),
    fcmOptions: new FcmOptions(
        'fcm',
    )
);

// Send the message and get the response
$response = $fcm->send()->message($message);
```