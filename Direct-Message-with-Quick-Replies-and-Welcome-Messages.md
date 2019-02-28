To run these tests yourself you can setup using the following and enter your own API keys. Your API keys will need to have direct message permission. You can check this in the settings and permission of your API keys. You'll also need someone to receive your test messages because send some quick reply types does not work if you send them to yourself. Welcome messages also won't work without someone to test it for you. 

```python
import tweepy
from tweepy import OAuthHandler

API_KEY = 'xxxxxxxxxxxxxxxxx'
API_SECRET = 'xxxxxxxxxxxxxxxxx'
ACCESS_TOKEN = 'xxxxxxxxxxxxxxxxx'
ACCESS_SECRET = 'xxxxxxxxxxxxxxxxx'

auth = OAuthHandler(API_KEY, API_SECRET)
auth.set_access_token(ACCESS_TOKEN, ACCESS_SECRET)
api = tweepy.API(auth_handler=auth)
```


## Direct Message with Quick Reply Options
Refer to https://developer.twitter.com/en/docs/direct-messages/quick-replies/api-reference/options for more information about quick reply options.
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
try:
    message = api.send_direct_message(user_id=recipient_id, text=message_text, **kwargs)
except tweepy.RateLimitError as trle:
    print("Tweepy Rate Limit Error")
    print(trle)
except tweepy.TweepError as te:
    print("Tweepy General Error")
    print(te)

message._json
```

This is how the message will appear to the recipient. 

<img src="https://github.com/machine-uprising/tweepy-devtest/blob/master/dm_testing/images/Quick%20Reply%20Options.jpg" height="75%" width="75%" alt="Tweepy Direct Message with Quick Reply Options">


## Direct Message with Call to Action buttons
Refer to https://developer.twitter.com/en/docs/direct-messages/buttons/api-reference/buttons for more info about Call to Action buttons. 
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
try:
    message = api.send_direct_message(user_id=recipient_id, text=message_text, **kwargs)
except tweepy.RateLimitError as trle:
    print("Tweepy Rate Limit Error")
    print(trle)
except tweepy.TweepError as te:
    print("Tweepy General Error")
    print(te)

message._json
```

This is how the message will appear to the recipient.

<img src="https://github.com/machine-uprising/tweepy-devtest/blob/master/dm_testing/images/Quick%20Reply%20CTAs.jpg" height="75%" width="75%" alt="Tweepy Direct Message with Quick Reply Call To Action buttons">


## Direct Message with media and Quick Reply Options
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
try:
    messages = api.send_direct_message(user_id=recipient_id, text=message_text, **kwargs)
except tweepy.RateLimitError as trle:
    print("Tweepy Rate Limit Error")
    print(trle)
except tweepy.TweepError as te:
    print("Tweepy General Error")
    print(te)
```

The message will look like this to the recipient. 

<img src="https://github.com/machine-uprising/tweepy-devtest/blob/master/dm_testing/images/Quick%20Reply%20Options%20with%20Media.jpg" height="75%" width="75%" alt="Tweepy Direct Message with media and Quick Reply Options">


## Welcome Message with Call To Action buttons
Welcome messages can be created so that when a user starts a conversation with you by direct message they will automatically receive a message to welcome them.

### Create a new Welcome Message
Refer to https://developer.twitter.com/en/docs/direct-messages/welcome-messages/overview for more information about Welcome Messages.
```python 
wm_name = 'Welcome Message with CTAs'
wm_text = 'Hi! Thanks for stopping by. Check out some links.'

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
kwargs.update({'ctas':ctas})

welcome_message = api.new_welcome_message(name=wm_name,text=wm_text, **kwargs)

print(welcome_message._json)
```
** Response from creating a new Welcome Message **
You need to 'id' value from the Welcome Message to create a new Welcome Message rule. 
```python
{'id': '1234567890',
 'created_timestamp': '1551365495453',
 'message_data': {'text': 'Hi! Thanks for stopping by. Check out some links.',
  'entities': {'hashtags': [], 'symbols': [], 'user_mentions': [], 'urls': []},
  'ctas': [{'type': 'web_url',
    'label': 'Tweepy Docs',
    'url': 'http://docs.tweepy.org/en/latest/api.html',
    'tco_url': 'https://t.co/8UbDhjKGpV'},
   {'type': 'web_url',
    'label': 'Tweepy GitHub',
    'url': 'https://github.com/tweepy/tweepy',
    'tco_url': 'https://t.co/DQjCiVJaEH'},
   {'type': 'web_url',
    'label': 'Tweepy.org',
    'url': 'http://tweepy.org',
    'tco_url': 'https://t.co/7jf56xFbUG'}]},
 'source_app_id': '*****************',
 'source_app': {'id': '*****************',
  'name': 'Name of Application',
  'url': 'https://url-of-application.com'}}
```

The welcome message created above will return a welcome message response that contains the ID number of the welcome message. The ID number is used to create a new Welcome Message Rule. Although not clearly stated you can only have one rule created. If you already have a welcome message rule created for your profile then creating another rule will produce an error. You have to delete the current rule before creating a new rule. 

### Create Welcome Message Rule
```python
welcome_message_id = '1234567890'
new_wm_rule = api.new_welcome_message_rule(welcome_message_id=welcome_message_id)

print(new_wm_rule)
```
** Response from creating a new Welcome Message **
```python 
{'id': '112233445566778899',
 'created_timestamp': '1551365535107',
 'welcome_message_id': '1234567890'}
```

This is how the Welcome Message will appear to the user when they want to send you a direct message.

<img src="https://github.com/machine-uprising/tweepy-devtest/blob/master/dm_testing/images/Welcome%20Message%20with%20Quick%20Reply%20Options.jpg" height="75%" width="75%" alt="Tweepy Welcome Message with Quick Reply Options">



