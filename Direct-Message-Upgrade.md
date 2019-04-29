# Examples of sending direct messages 
(With the upgrade direct message API endpoints in Tweepy)

## Setup 
```python
import tweepy
from tweepy import OAuthHandler

API_KEY = 'xxxxxxxxxx'
API_SECRET = 'xxxxxxxxxx'
ACCESS_TOKEN = 'xxxxxxxxxx'
ACCESS_SECRET = 'xxxxxxxxxx'

auth = OAuthHandler(API_KEY, API_SECRET)
auth.set_access_token(ACCESS_TOKEN, ACCESS_SECRET)
api = tweepy.API(auth_handler=auth)
```
## Get Direct Messages
```python
messages = list()
messages = api.direct_messages(count=5)

for message in messages:
    print(message._json)
```

## Get Direct Messages (using Cursor)
```python
for message in tweepy.Cursor(api.direct_messages).items(5):
    print(message._json)
```
## Send Direct Message - Basic
```python
recipient_id = '<enter twitter id of recipient>'
message_text = '<enter message text>'
message = api.send_direct_message(recipient_id, text)

print(message._json)
```

## Send Direct Message - with Quick Reply Options
```python
quick_reply = {
    "type":"options",
    "options": [
        {
            "label":"Option 1",
            "description":"Description for Option 1",
            "metadata":"external_id_1"
        },
        {
            "label":"Option 2",
            "description":"Description for Option 2",
            "metadata":"external_id_2"
        }
    ]
}

kwargs = dict()
kwargs["quick_reply"] = quick_reply

recipient_id = '<enter twitter id of recipient>'
message_text = 'Test DM with Quick Reply Options'
message = api.send_direct_message(recipient_id=recipient_id, message_text=message_text, **kwargs)

print(message._json)
```

## Send Direct Message - with Call To Action buttons
```python
ctas = [
    {
        "type":"web_url",
        "label":"Tweepy Docs",
        "url":"http://docs.tweepy.org/en/latest/api.html"
    },
    {
        "type":"web_url",
        "label":"Tweepy GitHub",
        "url":"https://github.com/tweepy/tweepy"
    },
    {
        "type":"web_url",
        "label":"Tweepy.org",
        "url":"http://tweepy.org"
    }
]

kwargs = dict()
kwargs["ctas"] = ctas

recipient_id = '<enter twitter id of recipient>'
message_text = 'Test DM with Call to Action buttons'
message = api.send_direct_message(recipient_id=recipient_id, message_text=message_text, **kwargs)

print(message._json)
```


## Send Direct Message - with Media Upload Async
```python
media_filename = r"<path to media>"
media_category = 'dm_image'

upload_media = {
    'media_filename':media_filename,
    'media_category':media_category
}

kwargs = dict()
kwargs["media_upload"] = upload_media

recipient_id = '<enter twitter id of recipient>'
message_text = 'Test DM with Media Upload'
message = api.send_direct_message(recipient_id=recipient_id, message_text=message_text, **kwargs)

print(message._json)
```

## Combine Media with Quick Reply Options
It is possible to send direct messages that show a media file (image, gif, video) with the quick reply options. Just add both the media file and the quick reply style (options, call to action buttons) to the kwargs.
