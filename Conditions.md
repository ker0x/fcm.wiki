You can build condition by using the `\Kerox\Fcm\Model\Message\Condition` class.

Usage
-----

```php
use Kerox\Fcm\Model\Message\Condition;

$condition = new Condition();
```

* [And](https://github.com/ker0x/fcm/wiki/Conditions#and)
* [Or](https://github.com/ker0x/fcm/wiki/Conditions#or)
* [Not](https://github.com/ker0x/fcm/wiki/Conditions#not)
* [Simple subcondition](https://github.com/ker0x/fcm/wiki/Conditions#simple-subcondition)
* [Advanced subcondition](https://github.com/ker0x/fcm/wiki/Conditions#advanced-subcondition)

And
---

```php
$condition->and('TopicA', 'TopicB');
```

Result: `'TopicA' in topics && 'TopicB' in topics`


Or
--

```php
$condition->or('TopicA', 'TopicB');
```

Result: `'TopicA' in topics || 'TopicB' in topics`

Not
---

```php
$condition->not('TopicA');
```

Result: `!('TopicA' in topics)`

Simple subcondition
-------------------

```php
$condition->and('TopicA', function () {
    return (new Condition())->or('TopicB', 'TopicC');
});
```

Result: `'TopicA' in topics && ('TopicB' in topics || 'TopicC' in topics)`

Advanced subcondition
---------------------

```php
$condition = (new Condition)->and('TopicA', function () {
    return (new Condition())->or('TopicB', function () {
        return (new Condition())->and('TopicC', 'TopicD', function () {
           return (new Condition())->not('TopicE');
        });
    });
});
```

Result: `'TopicA' in topics && ('TopicB' in topics || ('TopicC' in topics && 'TopicD' in topics && (!('TopicE' in topics))))`
