The main module in Shizuka.

## Authorization
### User
Via <code>[Login and password](https://ethosa.github.io/shizuka/shizuka/vk/vk.html#newVk%2CSomeInteger%2Cstring%2Cstring)</code>:
```nim
var vk = newVk(89123456789, "your password")
```

Via <code>[access_token](https://ethosa.github.io/shizuka/shizuka/vk/vk.html#newVk%2Cstring%2Cstring)</code>:
```nim
var vk = newVk(access_token="your access token here")
```

### Group
```nim
var vk = newVk("your access token here", 123456789)
```

## Calling methods
### Without macro
```nim
var response = await vk.callVkMethod("users.get", %*{"user_ids": "akihayase"})
```

### With <code>[~](https://ethosa.github.io/shizuka/shizuka/core/compiletime.html#~.m%2Cuntyped%2Cuntyped)</code> macro
```nim
var response = await vk~users.get(user_ids="akihayase")
```

## Receiving real-time events

### Without macro
```nim
var
  vk = newVk(...)
  lp = vk.newLongpoll()

for event in lp.listen():
  if event["type"].getStr == "message_new":
    echo event
```

### With <code>[@](https://ethosa.github.io/shizuka/shizuka/core/compiletime.html#%40.m%2CVkRef%2Cuntyped%2Cuntyped)</code> macro
```nim
var
  vk = newVk(...)
  lp = vk.newLongpoll()

vk@message_new(event):
  echo event

lp.run()
```

Closes events handler:
```nim
lp.close()
```


