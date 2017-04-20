When the `fatsecretR` library is loaded, a `fatsecret` (S4) object will be assigned into the global environment. This object helps to manage essential parameters when making API requests.

```R
> library(fatsecretR)
> ls()
[1] "fatsecret"

> class(fatsecret)
[1] "fatsecret"
attr(,"package")
[1] "fatsecretR"

> slotNames(fatsecret)
[1] "ConsumerKey"     "SharedSecret"    "oauthConsumer"   "RESTURL"        
[5] "httpMethod"      "signatureMethod" "oauthVersion"    "timestamp"      
[9] "nonce"
```

The object show method will inform you if API keys have been added and when the object was last 'Timestamped' and thus; used in an API request.

```R
> fatsecret

fatsecret S4 object 
 
For more details, please visit https://github.com/wilsontom/fatsecretR/wiki 
 
No API ConsumerKey has been added yet
 
No API SharedSecret has been added yet
 
Last timestamp: 
no timestamp available
```

Your API keys can be then be added to the object;

```R
> APIkeys(fatsecret, token = "api_token", secret = "api_secret")

> fatsecret
fatsecret S4 object 
 
For more details, please visit https://github.com/wilsontom/fatsecretR/wiki 
 
API ConsumerKey available
 
API SharedSecret available
 
Last timestamp: 
no timestamp available
```

The main method is 'fatsecretR'. This method will allow you to execute the implemented API requests. The fatsecret developers website; gives an API method reference. The names of API methods are not like-for-like in fatsecretR. 

The `methods` slot in `fatsecret` gives a description of currently available methods;

```R
> fatsecret@methods
       RESTful                 method       oauth_param signature
1      getFood           foods.search search_expression         1
2    getFoodID               food.get           food_id         1
3 getFoodMonth food_entries.get_month              date         2
4 getFoodEntry       food_entries.get              date         2
5   getProfile            profile.get                           1
6  makeProfile         profile.create           user_id         1
```

__method__ is the API method as described in the fatsecret API method reference and `RESTful` is the name of it's implementation in fatsecretR. __oauth_param__













