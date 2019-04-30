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

## Standard Welcome Message
A standard welcome message only includes the 'text' of the message and an optional 'name' for the welcome message. 
```python
wm_name = 'Standard Welcome Message'
wm_text = 'Hi! Thanks for stopping by.'

welcome_message = api.new_welcome_message(name=wm_name,text=wm_text)
```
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

### Welcome Message with Media 
Welcome messages can also be setup using image/video media in the same way as attaching media to a Direct Message. 
Attaching media to welcome messages requires that the 'shared' property of the media be set to True. This has been configured inside the endpoints; **api.new_welcome_message()** and **api.welcome_message_update()**

### Create Welcome Message Rule
Welcome Message Rules are required for the welcome message to be displayed to people who try to send a direct message to the user. It is possible to have multiple welcome messages created in the user's Twitter Profile but it is currently only possible to have one active welcome message. 

To create a new welcome message rule you need to know the id number of the welcome message you want to use. 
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

If the user wants to change the active welcome message it is not possible to just add a new welcome message rule. Using the api.new_welcome_message_rule() when a rule is already active will result in an error being returned from the API. 
```python
tweepy.error.TweepError: [{'code': 214, 'message': 'user already has the max number of welcome message rules: 1'}]
```

To change the active welcome message the user first has to delete the current welcome message rule and then create a new welcome message rule. 

### View Active Welcome Message Rule
To see the active welcome message rule the user can use the api.welcome_message_rules() endpoint or the api.get_welcome_message_rule() if they know the 'id' value of the rule they are looking for.
```python
wm_rules = api.welcome_message_rules()
for wmr in wm_rules:
    print(wmr._json)
```

### Delete Welcome Message Rule
```python
welcome_message_id = '1234567890'
del_wm_rule = api.delete_welcome_message_rule(id=welcome_message_id)

print(del_wm_rule)
```
The destroy_welcome_message_rule() endpoint uses a 'DELETE' request. The Twitter API responds with a '204 No Content' for 'DELETE' requests. Therefore the model response for destroy_welcome_message_rule() is:
```python
WelcomeMessageRule(_api=<tweepy.api.API object at 0x0000024F778947F0>, _json={'Response 204': 'No Response Content'}, Response 204='No Response Content')
```