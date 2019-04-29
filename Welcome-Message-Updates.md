Updating Welcome Messages is done at an **atomic level**. This means that updating a welcome message will overwrite the existing welcome message and only update the parameters that are provided by the user for updating. 

Therefore, if a welcome message includes Quick Reply options in the original message and the update only includes the 'text' parameter for updating the Quick Reply options will be removed from the Welcome Message. 

To allow proper updating of the Welcome Message without having to resupply all parameters for the existing Welcome Message data structure. The api.welcome_message_update() has built-in functionality to rebuild the existing message and then update the parameters that have been provided for updating. 

The api.welcome_message_update() includes an 'overwrite' keyword argument so that if the user does want to completely override all information in the existing welcome message it is possible. The 'overwrite' keyword argument is a simple boolean operator.

### Overwrite keyword argument rules:
1. **True** : updates the existing message and keep all properties that were not provided for updating. 
2. **False** : Will replace the entire content of the Welcome Message based only on the new parameters provided by the user. 