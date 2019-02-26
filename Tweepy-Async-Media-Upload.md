# Tweepy Async Media Upload 

## Setup
```python
API_KEY = 'xxxxxxxxxxx'
API_SECRET = 'xxxxxxxxxxx'
ACCESS_TOKEN = 'xxxxxxxxxxx'
ACCESS_SECRET = 'xxxxxxxxxxx'

auth = OAuthHandler(API_KEY, API_SECRET)
auth.set_access_token(ACCESS_TOKEN, ACCESS_SECRET)
api = tweepy.API(auth_handler=auth)
```

## Media File Variables
```python
media_filename = r"<enter path and filename>"
media_category = '<enter twitter media category>'

media = {
    'media_filename':media_filename,
    'media_category':media_category
}
```

## Upload media file to Twitter
```python
media_upload = api.media_upload_async(**upload_async_kwargs)
```

## View upload media result 
```python
print(media_upload)

{'media_id': 1099044556346146817,
 'media_id_string': '1099044556346146817',
 'expires_after_secs': 86400,
 'media_key': '5_1099044556346146817'}

```

The **media_id** returned from the upload can be used in sending direct messages or post a status update. 