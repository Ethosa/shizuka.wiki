This is an asynchronous module for upload files in the message, wall, etc.

## Usage
```nim
var response = waitFor vk.uploader.METHODNAME(params)
```

## Message photo uploading
```nim
var response = waitFor vk.uploader.message_photo(@["file.png"], 2_000_000_001)
var photos = vk.uploader.format(response)
var resp = waitFor vk~messages.send(attachment=photos, peer_id=2_000_000_001, ...)
```
