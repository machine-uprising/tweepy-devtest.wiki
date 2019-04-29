The new Twitter API endpoint for reading Direct Messages introduced a new cursoring style that is different to standard Twitter API cursoring. The standard Twitter cursor method is a next_cursor, previous_cursor method to allow forward and backward cursor movements.

The Direct Message cursor style only allows forward cursoring through messages. Is it not possible to go back or use a prev_cursor option.

When using cursoring to retrieve direct messages [api.py - direct_messages()] the process will fail with the existing Tweepy cursoring structure because this Twitter endpoint for direct messages does not accept a "cursor=-1" parameter. 

**Current Cursor Handling in cursors.py**
```python
#cursors.py
CursorIterator(object):
    def __init__():
        ...
        self.next_cursor = start_cursor or -1
        ...
    def next(self):
        if self.next_cursor == 0 or (self.limit and self.num_tweets == self.limit):
            raise StopIteration
        data, cursors = self.method(cursor=self.next_cursor,*self.args,**self.kargs)
        ...
    ...
```
The twitter endpoint for getting direct messages is **/1.1/direct_messages/events/list.json**
The docs show that cursor is an optional parameter but unlike other cursor-able endpoints it will not accept the "-1" value to being cursoring. Using the "-1" value results in a Twitter error response of:
**{"errors":[{"code":214,"message":"invalid cursor"}]}**

The direct message endpoint also does not return the standard cursor response containing:
[next_cursor,next_cursor_str,prev_cursor,prev_cursor_str]
It only returns a "next_cursor" value that is string data, not a numeric cursor iterator. See example below from https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference/list-events
```python 
{
  "next_cursor": "AB345dkfC",
  "events": [
    { "id": "110", "created_timestamp": "5300", ... },
    { "id": "109", "created_timestamp": "5200", ... },
    { "id": "108", "created_timestamp": "5200", ... },
    { "id": "107", "created_timestamp": "5200", ... },
    { "id": "106", "created_timestamp": "5100", ... },
    { "id": "105", "created_timestamp": "5100", ... },
    ...
  ]
}
```

## Steps to implement Cursoring for Direct Message endpoints
On the first execution of a direct message cursor the cursor parameter cannot be sent as a session.param value because it will cause the API request to fail. JsonParser expects to find 'cursor' in session.params to identify that cursoring is active. See below.
```python
#parser.py
class JSONParser(Parser):
    ...
    def parse(self, method, payload):
        ...
        needs_cursors = 'cursor' in method.session.params
        ...
```
Twitter API will not accept the 'cursor=-1' parameter so a workaround is required to enable direct messaging cursor and minimising impact on existing functionality. 

### 1. Add a new parameter 'dmcursor=True' to direct_messages() in api.py
The dmcursor parameter is used to notify bind_api() that the direct message cursoring style is required for the request.

```python
#api.py
    @property
    def direct_messages(self):
        ...
        return bind_api(
            api=self,
            ...
            dmcursor=True
        )
```

### 2. Add a catcher to binder.py to push 'dmcursor' into _call. 
Cursors are currently handled in binder.py using the 'pagination_mode' that is attached to the _call function. This code is shown below. 
```python
#binder.py
    # Set pagination mode
    if 'cursor' in APIMethod.allowed_param:
        _call.pagination_mode = 'cursor'
    elif 'max_id' in APIMethod.allowed_param:
        if 'since_id' in APIMethod.allowed_param:
            _call.pagination_mode = 'id'
    elif 'page' in APIMethod.allowed_param:
        _call.pagination_mode = 'page'

    return _call
```

Direct message cursoring uses the additional **dmcursor** parameter to identify the new iterator for direct message cursors. This is done by adding an additional parameter to the _call object. The below code block is insert directly before the **return _call** in binder.py

```python
#binder.py
    if APIMethod.dmcursor \
        and 'cursor' in APIMethod.allowed_param:
        _call.dmcursor = True
    else:
        _call.dmcursor = False
```

So the full cursor and pagination mode setup in binder.py is now. 
```python
#binder.py
    # Set pagination mode
    if 'cursor' in APIMethod.allowed_param:
        _call.pagination_mode = 'cursor'
    elif 'max_id' in APIMethod.allowed_param:
        if 'since_id' in APIMethod.allowed_param:
            _call.pagination_mode = 'id'
    elif 'page' in APIMethod.allowed_param:
        _call.pagination_mode = 'page'

    if APIMethod.dmcursor \
        and 'cursor' in APIMethod.allowed_param:
        _call.dmcursor = True
    else:
        _call.dmcursor = False

    return _call
```

### 3. Modify **cursor.py** to identify the dmcursor style and create a new CursorIterator called DmCursorIterator.
Because the cursoring style for direct messages is different to the standard cursor model a new **DmCursorIterator** is created to handled the direct message cursor style.
The **class Cursor(object)** is modified to identify when the "DmCursorIterator" is required by looking for "method.dmcursor".

```python
#cursor.py
class Cursor(object):
    """Pagination helper class"""
    def __init__(self, method, *args, **kargs):
        if hasattr(method, 'pagination_mode'):
            if method.pagination_mode == 'cursor':
                if method.dmcursor:
                    self.iterator = DmCursorIterator(method,args,kargs)
                else:
                    self.iterator = CursorIterator(method, args, kargs)
            elif method.pagination_mode == 'id':
                self.iterator = IdIterator(method, args, kargs)

```
The **DmCursorIterator** is initially a direct copy of the **CursorIterator** which is then modified in the next step to handled the direct message style of cursors.

### 4. Modify **DmCursorIterator** to handle direct message cursor style
As mentioned about in the introduction, direct message cursors are different to the standard cursors in the Twitter API. Direct Message cursors have only a 'next_cursor' option whereas standard cursors have both a 'next_cursor' and 'prev_cursor' option. The 'next_cursor' value is also a string value instead of a numeric value. Another issue with direct message cursors is that an initial cursor value cannot be provided otherwise the Twitter API will error. The default 'next_cursor' value initialized in the DmCursorIterator is still -1 but when the next() function of the cursor is executed a check is made for 'next_cursor == -1' to add a new keyword argument to the method object. 

```python
#cursor.py
class DmCursorIterator(BaseIterator):
    ...
    def next()
        ...
        if self.next_cursor == -1:
            self.kargs.update({'dmcursor':'active'})
            data, cursors = self.method(*self.args,**self.kargs)
        else:
            data, cursors = self.method(cursor=self.next_cursor,*self.args,**self.kargs)
        ...
```
Now if the 'self.next_cursor' value equals -1 the cursor parameter is excluded to avoid Twitter's invalid cursor error.
The modified **next()** function also adds **{'dmcursor':'active'}** to the kargs that are return to **binder.py-_call(...)**

### 5. Modify _call(*args,**kwargs) function in binder.py to identify the 'dmcursor' kwarg
The _call() function in binder.py is now modified to check if the 'dmcursor' key:value pair has been added to the method. 
```python
#binder.py
def _call(*args, **kwargs):
    dmcursor = kwargs.get('dmcursor',None)
    method = APIMethod(args, kwargs)
    if dmcursor:
        method.session.headers['tweepy_dmcursor'] = dmcursor
    if kwargs.get('create'):
        return method
    else:
        return method.execute()
```
The added code checks if 'dmcursor' exists in the kwargs being passed into _call(). If it exists a session.headers entry of **'tweepy_dmcursor' = dmcursor** is added to the method so that the direct message cursor can be identified when parsing the response from the API.

### 6. Modify JsonParser in parsers.py
To correctly parse the direct message cursor when the API response is received a modification is made to the JsonParser in parsers.py. Because on the first execution of the direct message cursor model the 'cursor' value cannot be included in the session.params the JsonParser will also check if the 'tweepy_dmcursor' value exists in the method.session.headers to create the 'needs_cursors' boolean value. This 'tweepy_dmcursor' value was added to the method in step 5.
```python
#parser.py
class JSONParser(Parser):
    ...
    def parse(self, method, payload):
        ...
        needs_cursors = 'cursor' in method.session.params or \
                        'tweepy_dmcursor' in method.session.headers

        if needs_cursors and isinstance(json, dict) \
                and 'previous_cursor' in json \
                and 'next_cursor' in json:
            cursors = json['previous_cursor'], json['next_cursor']
            return json, cursors
        elif needs_cursors and isinstance(json, dict) \
               and 'next_cursor' in json \
               and 'previous_cursor' not in json:
            cursors = None, json['next_cursor']
            return json, cursors
        else:
            return json
        ...
```
This also required a new **elif** statement because the direct message endpoint never returns a 'prev_cursor'. To handle the missing 'prev_cursor' value from the API response a None value is inserted into the 'prev_cursor' value to minimise the modifications required in the DmCursorIterator of cursors.py. 

Now when the cursors are return to the DmCursorIterator the next() function can correctly handle the next iteration of the cursor.

This now lets cursoring work for direct messages! The implementation should also be easy to manage and switch-off if Twitter decide to migrate direct message cursoring to be inline with the standard cursor method.

Any thoughts or suggestions more than welcome.