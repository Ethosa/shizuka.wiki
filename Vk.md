The main module in Shizuka.

## Authorization
### User
Via <code>[Login and password](https://ethosa.github.io/shizuka/shizuka/Vk.html#Vk%2Cstring%2Cstring)</code>:
```nim
import shizuka

var vk = Vk("89123456789", "your password", debug=true) # debug param optional.
```

Via <code>[access_token](https://ethosa.github.io/shizuka/shizuka/Vk.html#Vk%2Cstring%2Cint)</code>:
```nim
import shizuka

var vk = Vk(access_token="your access token here", debug=true)
```

### Group
```nim
import shizuka

var vk = Vk(access_token="your access token here", group_id=123456789, debug=true)
```

## Calling methods
### Sync
Without macro:
```nim
var response = vk.call_method("users.get", %*{"user_ids": "akihayase"})
```

With <code>[~](https://ethosa.github.io/shizuka/shizuka/Vk.html#~.m%2C%2Cuntyped)</code> macro:
```nim
var response = vk~users.get(user_ids="akihayase")
```

### Async
Without macro:
```nim
var response = waitFor vk.call_method("users.get", %*{"user_ids": "akihayase"})
```

With <code>[~](https://ethosa.github.io/shizuka/shizuka/Vk.html#~.m%2C%2Cuntyped)</code> macro:
```nim
var response = waitFor vk~users.get(user_ids="akihayase")
```

## Receiving real-time events

### Without macro
```nim
for event in vk.longpoll.listen():
  if event["type"].getStr == "message_new":
    echo event
```

### With <code>[eventhandler](https://ethosa.github.io/shizuka/shizuka/Vk.html#eventhandler.m%2CAsyncVkObj%2Cuntyped)</code> macro
```nim
var vk = Vk(...)

# This proc will called when got new event with type "message_new".
proc message_new(event: JsonNode) {. async, eventhandler: vk .} =
  echo event

vk.start_listen
```

### With <code>[@](https://ethosa.github.io/shizuka/shizuka/Vk.html#%40.m%2CAsyncVkObj%2Cuntyped%2Cuntyped)</code> macro
```nim
var vk = Vk(...)

vk@message_new(event):
  echo event

vk.start_listen
```


