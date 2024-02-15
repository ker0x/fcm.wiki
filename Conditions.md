You can build condition by using the `\Kerox\Fcm\Model\Target\Condition` class.

Usage
-----

* [Condition::and](https://github.com/ker0x/fcm/wiki/Conditions#and)
* [Condition::or](https://github.com/ker0x/fcm/wiki/Conditions#or)
* [Condition::not](https://github.com/ker0x/fcm/wiki/Conditions#not)
* [Simple subcondition](https://github.com/ker0x/fcm/wiki/Conditions#simple-subcondition)
* [Advanced subcondition](https://github.com/ker0x/fcm/wiki/Conditions#advanced-subcondition)

And
---

```php
use Kerox\Fcm\Model\Target\Condition;

$condition = Condition::and('TopicA', 'TopicB');
```

Result: `'TopicA' in topics && 'TopicB' in topics`


Or
--

```php
use Kerox\Fcm\Model\Target\Condition;

$condition = Condition::or('TopicA', 'TopicB');
```

Result: `'TopicA' in topics || 'TopicB' in topics`

Not
---

```php
use Kerox\Fcm\Model\Target\Condition;

$condition = Condition::not('TopicA', 'TopicB');
```

Result: `!('TopicA' in topics)`

Simple subcondition
-------------------

```php
use Kerox\Fcm\Model\Target\Condition;

$condition = Condition::and('TopicA', fn () => Condition::or('TopicB', 'TopicC'));
```

Result: `'TopicA' in topics && ('TopicB' in topics || 'TopicC' in topics)`

Advanced subcondition
---------------------

```php
$condition = Condition::and(
    'TopicA',
    fn () => Condition::or(
        'TopicB',
        fn () => Condition::and(
            'TopicC', 
            'TopicD', 
            fn () => Condition::not('TopicE')
        )
    )
);
```

Result: `'TopicA' in topics && ('TopicB' in topics || ('TopicC' in topics && 'TopicD' in topics && (!('TopicE' in topics))))`
