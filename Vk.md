The main module in Shizuka.

## Authorization
### User
Via Login and password:
```nim
import shizuka

var vk = Vk("89123456789", "your password", debug=true) # debug param optional.
```

Via access_token:
```nim
import shizuka

var vk = Vk(access_token="your access token here", debug=true)
```

### Group
```nim
import shizuka

var vk = Vk(access_token="your access token here", group_id=123456789, debug=true)
```
