---
title: File Tools
description: 'File Tools Page'
---

This tools provides a way of downloading and verifying files.

## Functions

### download (url, location, fileName)

This function downloads the declared file.

It takes the following parameters:

+ `url`: URL of the object you want to download. `${resourcePath}` is replaced with the `RESOURCE_SERVER` address.
+ `location`: Download destination without the file name
+ `fileName`: File Name

It will return `true` / `false` dependent on whether the file downloads successfully. Downloads are tried up to 5 times with
a growing delay. Most `4xx` errors are not retried.

If the client is offline, the function rejects with:

```
Version Installation is corrupted! Please Reinstall with a stable internet connection. Issue With: <url>
```

### downloadCompressed (fileObject)

Downloads the LZMA file in the object's `compressed` field, checks it and unpacks it to `destination` / `fileName`.

It will return `true` / `false` dependent on whether this succeeds. It can also reject, for example if the client is
offline or the data cannot be unpacked.

### validate (fileObject)

This function takes a file object in the [following format](/engine/controllers/queue#queue-format).

It will resolve:

+ `true` if the checksum matches
+ `"pass"` if the `sha1` is `NONE` and the file exists, or the destination is `no path`
+ the `fileObject` if the file is missing or the checksum does not match

### createUUID()

Returns a random v4 UUID. This is used for session IDs.
