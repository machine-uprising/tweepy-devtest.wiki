# Examples of sending direct messages 
(With the upgrade direct message API endpoints in Tweepy)
**NOTE:** To run these tests yourself you can setup using the following and enter your own API keys. Your API keys will need to have direct message permission. You can check this in the settings and permission of your API keys. You'll also need someone to receive your test messages because send some quick reply types does not work if you send them to yourself. Welcome messages also won't work without someone to test it for you. 


## API Setup 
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
## Get (Read) Direct Messages 
### Get Direct Messages
Retrieving direct messages on the new Twitter API endpoints only required updating the endpoint url and allowed parameters. 
```python
messages = list()
messages = api.direct_messages(count=5)

for message in messages:
    print(message._json)
```

### Get Direct Messages (using Cursor)
Retrieving direct messages using the Tweepy Cursor required the implementation of a new cursoring model in tweepy. More information about the direct message cursoring model can be found here [Direct Message Cursorsing](https://github.com/machine-uprising/tweepy-devtest/wiki/Direct-Message-Cursoring).

To use cursoring for direct messages is the same as existing cursor usage styles in Tweepy.

```python
for message in tweepy.Cursor(api.direct_messages).items(5):
    print(message._json)
```
## Sending Direct Messages 
Twitter has updated direct messages to include additional options such as quick reply, call to action buttons, and a new async method for uploading media used in direct messages. 

Sending direct messages required a significant update to the existing endpoint. Sending direct messages is now done using a JSON formatted collection sent in the body of the request with a Content-Type of 'application-json'. The required adding some new parameters to both **api.py** and **binder.py**. These new parameters are:
1. post_json: Boolean identifier to show that the endpoint uses a JSON formatted collection when sending the request to the API. The post_json value is also used to determine the request type being issued by bind_api() in the execute() stage. When the post_json request method is used an additional Header ('Content-Type':'application/json') is added to the request.
2. json_param: List object that is used to reference the particular keyword arguments passed into bind_api() that need to be extracted from the keyword arguments and built into the JSON formatted collection. 


### Send Direct Message - Simple
Simple direct messages only include a recipient of the direct message and text for the direct message. They do not include any of the additional new direct message options or media. 

```python
recipient_id = '<enter twitter id of recipient>'
message_text = '<enter message text>'
message = api.send_direct_message(user_id=recipient_id, text=message_text)

print(message._json)
```

## Send Direct Message - with Quick Reply Options
Quick Reply Options are a button style that has been added to Direct Messages that allow the recipient of the message to simply click a button for a predefined response. 
Read more about [Quick Reply Options](https://developer.twitter.com/en/docs/direct-messages/quick-replies/api-reference/options).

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
        },
        {
            "label":"Option 3",
            "description":"Description for Option 3",
            "metadata":"external_id_3"
        }
    ]
}

kwargs = dict()
kwargs["quick_reply"] = quick_reply

recipient_id = '<enter recipient Twitter ID>'
message_text = 'This is a Quick Reply message with Options. Select an option and the sender will receive it as a reply'

message = api.send_direct_message(user_id=recipient_id, text=message_text, **kwargs)
```

This is how the message will appear to the recipient. 

<img src="https://github.com/machine-uprising/tweepy-devtest/blob/master/dm_testing/images/Quick%20Reply%20Options.jpg" height="75%" width="75%" alt="Tweepy Direct Message with Quick Reply Options">


## Send Direct Message - with Call To Action buttons
Call To Action [cta] buttons have been added to Direct Messages allowing for direct messages to include hyperlinks to external content and sites. 
Read more about [Call to Action Buttons](https://developer.twitter.com/en/docs/direct-messages/buttons/api-reference/buttons).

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

recipient_id = '<enter recipient Twitter ID>'
message_text = 'This is a Quick Reply message with Call To Action buttons. Select a button to open the webpage.'

message = api.send_direct_message(user_id=recipient_id, text=message_text, **kwargs)
```
This is how the message will appear to the recipient.

<img src="https://github.com/machine-uprising/tweepy-devtest/blob/master/dm_testing/images/Quick%20Reply%20CTAs.jpg" height="75%" width="75%" alt="Tweepy Direct Message with Quick Reply Call To Action buttons">


## Send Direct Message - with Media Upload Async
To test a Direct Message with media you will need a media file (gif, jpg, png, mp4) You will also need to enter the 'media category' [dm_image, dm_gif, dm_video] depending on the media type your are using.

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

**NOTE:**
To test a Direct Message with media you will need a media file (gif, jpg, png, mp4)
You will also need to enter the 'media category' [dm_image, dm_gif, dm_video] depending on the media type your are using

```python
media_filename = r"<enter filename and path of media file>"
media_category = '<enter media category>'

upload_async_kwargs = {
    'media_filename':media_filename,
    'media_category':media_category
}

kwargs = dict()
kwargs.update({"media_upload":upload_async_kwargs})

quick_reply = {
    "type":"options",
    "options": [
        {
            "label":"Yes it is",
            "description":"Yes the smiley face looks pretty happy",
            "metadata":"external_id_1"
        },
        {
            "label":"No not really",
            "description":"No it doesn't look happy to me",
            "metadata":"external_id_2"
        }
    ]
}

kwargs.update({"quick_reply":quick_reply})

recipient_id = '<enter recipient Twitter ID'>'
message_text = 'Does the smiley face look happy to you?'

messages = api.send_direct_message(user_id=recipient_id, text=message_text, **kwargs)
```

The message will look like this to the recipient. 

<img src="https://github.com/machine-uprising/tweepy-devtest/blob/master/dm_testing/images/Quick%20Reply%20Options%20with%20Media.jpg" height="75%" width="75%" alt="Tweepy Direct Message with media and Quick Reply Options">
