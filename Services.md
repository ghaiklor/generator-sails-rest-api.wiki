## Quick Overview

We are often face the problems with Amazon S3 integration or sending Push Notification to the phones.
So we decided to make re-usable Sails services for these tasks and published to npm.

Each service has own unified API and if we want to add support another storage, for instance, we just implement new module that implements unified API.

List with these Sails services contains the following:

+ [CipherService](https://github.com/ghaiklor/sails-service-cipher) (encoding\decoding ciphers)
+ [HashService](https://github.com/ghaiklor/sails-service-hash) (hashing\comparing hashes from\with plain data)
+ [ImageService](https://github.com/ghaiklor/sails-service-image) (crop\resize image, read IPTC block)
+ [LocationService](https://github.com/ghaiklor/sails-service-location) (geocode address and reverse geocoding from coordinates)
+ [MailerService](https://github.com/ghaiklor/sails-service-mailer) (send mailes)
+ [PaymentService](https://github.com/ghaiklor/sails-service-payment) (checkout\refund payments from credit\debit cards)
+ [PusherService](https://github.com/ghaiklor/sails-service-pusher) (sends push notification to Android\iOS)
+ [SmsService](https://github.com/ghaiklor/sails-service-sms) (sends SMS to phone number)
+ [SocialService](https://github.com/ghaiklor/sails-service-social) (get info from social network)
+ [StorageService](https://github.com/ghaiklor/sails-service-storage) (upload\download\remove files from storage)