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

ImageService lets you to work with images. Simple functionality: crop image, resize or get IPTC data from an image.

Example:

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    ImageService
      .thumbnail('my-image.jpg')
      .then(StorageService.upload)
      .then(res.ok)
      .catch(res.negotiate)
  }
};
```

### LocationService

LocationService needs when you are working with addresses and geocodes. It allows to you quickly get geocode from an address or otherwise get address from geocode.

Example:

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    LocationService
      .geocode('Kirovohrad, Ukraine')
      .then(res.ok)
      .catch(res.negotiate);
  }
};
```

### MailerService

MailerService sends mails to the specified recipient.

Example:

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    MailerService
      .send({
        to: req.param('to'),
        text: req.param('text')
      })
      .then(res.ok)
      .catch(res.negotiate);
  }
};
```

### PaymentService

PaymentService can quickly steal the money from a card :smiley:. Basically, it uses providers like Stripe or BrainTreePayments.

Example:

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    PaymentService
      .checkout({
        amount: req.param('amount'),
        cardNumber: req.param('cardNumber'),
        expMonth: req.param('expMonth'),
        expYear: req.param('expYear'),
        cvv: req.param('cvv')
      })
      .then(res.ok)
      .catch(res.negotiate);
  }
};
```

### PusherService

PusherService allows to you send push notification to the phones just with one line of code.

Example:

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    PusherService.ios
      .send(['PUSH_TOKEN_1', 'PUSH_TOKEN_2'], {
        title: req.param('title'),
        body: req.param('body')
      })
      .then(res.ok)
      .catch(res.negotiate);
  }
};
```

### SmsService

SmsService is the same as MailerService just sends to the phone numbers.

Example:

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    SmsService
      .send({
        recipient: req.param('phoneNumber'),
        message: req.param('message')
      })
      .then(res.ok)
      .catch(res.negotiate);
  }
};
```

### SocialService

SocialService is a simple wrapper around http requests and SDK of social networks. Allows to you grab info from a profile.

Example:

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    SocialService.facebook
      .getFriends(req.param('fb_access_token'))
      .then(res.ok)
      .catch(res.negotiate);
  }
};
```

### StorageService

StorageService is responsible for storing files on different providers. It has simple API that allows to you upload files to storages.

Example:

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    StorageService
      .upload('<SOURCE>', '<BUCKET>:<KEY>')
      .then(res.ok)
      .catch(res.negotiate);
  }
};
```