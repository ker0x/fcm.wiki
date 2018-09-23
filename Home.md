# Fcm

A PHP libray to send push notification with [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/)

## Warning

Version `2.x` of this library is a full rewrite to be compliant with [HTTP v1 API](https://firebase.google.com/docs/reference/fcm/rest/v1/projects.messages). If you are on Legacy HTTP API, then you should consider using version `1.x`

## Installation

To install this library, simply run `composer require kerox/fcm`

## Start

First, you have to create a Fcm instance

```php
use Kerox\Fcm\Fcm;

$fcm = new Fcm($oauthToken, $projectId);
```
