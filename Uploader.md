This is an asynchronous module for uploading files in the message, wall, etc.

## Usage
```nim
var upl = vk.newUploader()
```

## Message Photo Uploading
```nim
var
  photos = await upl.photoMessage(@["file.png"], 2_000_000_001)
  resp = await vk~messages.send(attachment=photos, peer_id=2_000_000_001, ...)
```
