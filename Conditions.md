You can build condition by using the `\Kerox\Fcm\Model\Message\Condition` class.

Usage
-----

```php
use Kerox\Fcm\Model\Message\Condition;

$condition = new Condition();
```

AND condition
-------------

```php
$condition->and('TopicA', 'TopicB');
```

Result: `'TopicA' in topics && 'TopicB' in topics`


OR condition
------------

```php
$condition->and('TopicA', 'TopicB');
```

Result: `'TopicA' in topics || 'TopicB' in topics`

NOT condition
-------------

```php
$condition->not('TopicA');
```

Result: `!('TopicA' in topics)`

Simple subcondition
-------------------

```php
$condition->and('TopicA', function () {
    return (new Condition)->or('TopicB', 'TopicC');
});
```

Result: `'TopicA' in topics && ('TopicB' in topics || 'TopicC' in topics)`

Advanced subcondition
---------------------

```php
$condition = (new Condition)->and('TopicA', function () {
    return (new Condition)->or('TopicB', function () {
        return (new Condition())->and('TopicC', 'TopicD', function () {
           return (new Condition())->not('TopicE');
        });
    });
});
```

Result: `'TopicA' in topics && ('TopicB' in topics || ('TopicC' in topics && 'TopicD' in topics && (!('TopicE' in topics))))`
