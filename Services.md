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

Each service has own repository (check the links above) where describes their API and configuration. All of these services is already included in generator in `api/services` so you can call it right away from your code.

## List of the services

### CipherService

CipherService is helping you to encode\decode ciphers.

We are using this service when working with JSON Web Tokens for authenticating users. When the user logs in the system, we've just call `CipherService.jwt.encodeSync(user.id)` for obtaining JWT. When JWT goes within request we call `CipherService.jwt.decodeSync(token)` for decoding and getting the `user.id` assigned to this token.

Example:

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    CipherService.jwt.encode(req.param('data')).then(res.ok).catch(res.negotiate);
  }
};
```

### HashService

HashService is helpful for hashing\comparing passwords.

Example:

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    HashService.bcrypt.hash(req.param('password')).then(res.ok).catch(res.negotiate);
  }
};
```

### ImageService

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    
  }
};
```

### LocationService

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    
  }
};
```

### MailerService

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    
  }
};
```

### PaymentService

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    
  }
};
```

### PusherService

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    
  }
};
```

### SmsService

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    
  }
};
```

### SocialService

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    
  }
};
```

### StorageService

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    
  }
};
```