# Welcome Message Cursoring

The new Twitter API endpoint for reading Welcome Messages introduced another new cursoring style that is different to standard Twitter API cursoring. The standard Twitter cursor method is a next_cursor, previous_cursor method to allow forward and backward cursor movements.

The welcome message cursor style is almost identical to the Direct Message endpoint cursor style (refer to my [Direct Message Cursoring](https://github.com/machine-uprising/tweepy-devtest/wiki/Direct-Message-Cursoring/) wiki for info). The only difference is that the Welcome Message endpoint will only return a 'next_cursor' value when it is required. This again complicated the cursoring style in Tweepy and needed updates in Cursor.py 

Read the [Direct Message Cursoring](https://github.com/machine-uprising/tweepy-devtest/wiki/Direct-Message-Cursoring) wikipage as the initial 5 steps for upgrading cursoring are the same between Direct Messages and Welcome Messages. The only additional change has been in the listed Step 6 of the updates made for Direct Messages. 

Step 6 in the upgrade process is now:

## 6. Modify JsonParser in parsers.py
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
        elif needs_cursors and isinstance(json,dict):
            cursors = None, 0
            return json, cursors
        else:
            return json
        ...
```
Welcome Message cursoring required an additional **elif** to identify when the 'next_cursor' attribute is not provided by Twitter. If tweepy has been set to run in cursor mode (eg. tweepy.Cursor(<endpoint name>).items()) then it excepts cursor identifiers ('next_cursor' and/or 'prev_cursor') to be provided in the API response. For the welcome message endpoint the 'next_cursor' is only sent in the response when a cursor is required. Without the additional **elif** to capture this scenario the cursor model breaks. 
The **elif** to handle the Welcome Message cursor style simply says that if cursoring has been switched on by the user and 'next_cursor' was not sent in the response by the API it will create a zero-value 'next_cursor'. When this zero-value is return to next() in Cursor.py it will result in a shutdown of the cursor instead of having a meltdown. 

Any thoughts or suggestions more than welcome.
