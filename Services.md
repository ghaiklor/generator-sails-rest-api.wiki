## Quick Overview

We are facing with a problems with Amazon S3 integration or sending Push Notification to Android\iOS very often. When integrating any provider\service you need to read their documentation and this documentation is different in each of them.

So we decided to make reusable Sails services for these tasks and published them to  the npm.

Each service has own unified API so that when you decide to move from Amazon S3 to Google Cloud Storage you don't need to rewrite your project.

List of these Sails services contains the following:

+ [CipherService](https://github.com/ghaiklor/sails-service-cipher) (encodes\decodes ciphers)
+ [HashService](https://github.com/ghaiklor/sails-service-hash) (hashes and compares with plain data)
+ [ImageService](https://github.com/ghaiklor/sails-service-image) (crops\resizes image, reads IPTC block)
+ [LocationService](https://github.com/ghaiklor/sails-service-location) (geocoding address and reverse geocoding from coordinates)
+ [MailerService](https://github.com/ghaiklor/sails-service-mailer) (sends mails)
+ [PaymentService](https://github.com/ghaiklor/sails-service-payment) (checkout\refund payments from credit\debit cards)
+ [PusherService](https://github.com/ghaiklor/sails-service-pusher) (sends push notification to Android\iOS)
+ [SmsService](https://github.com/ghaiklor/sails-service-sms) (sends SMS to a phone number)
+ [SocialService](https://github.com/ghaiklor/sails-service-social) (gets info from social networks)
+ [StorageService](https://github.com/ghaiklor/sails-service-storage) (uploads\downloads\removes files from storage)

## How to use them

Each service has own repository (check the links above) where described their API and configuration. All of these services is already included in generator in `api/services` so you can call it right away from your code.

## List of the services

### CipherService

CipherService is helping you to encode\decode ciphers. We are using this service when working with JSON Web Tokens for authenticating users. When user is sign-in we've just call `CipherService.jwt.encodeSync(user.id)`. When JWT goes within request we call `CipherService.jwt.decodeSync(token)` for decoding it and get `user.id` assigned to this token. A little example of using below.

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    jwt.encode('SOME_DATA').then(res.ok).catch(res.negotiate); // Encode SOME_DATA and print to console
    jwt.decode('SOME_JWT_TOKEN').then(res.ok).catch(res.negotiate); // Decode some token and print to console
    res.ok(jwt.encodeSync({foo: 'bar'})); // Encode object in sync mode and print to console JWT
    res.ok(jwt.decodeSync('SOME_JWT_TOKEN')); // Decode JWT and print to console result
  }
};
```

### HashService

```javascript
```

### ImageService

```javascript
```

### LocationService

```javascript
```

### MailerService

```javascript
```

### PaymentService

```javascript
```

### PusherService

```javascript
```

### SmsService

```javascript
```

### SocialService

```javascript
```

### StorageService

```javascript
```