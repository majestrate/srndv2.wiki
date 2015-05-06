# SRNdv2 JSONRPC API v 1.0

Objects are sent via socket files delimited by `<LF>.<LF>` aka `'\n.\n'`

If `Key` is set to null don't sign or verify

`Key` is a secret key if sent from the frontend to the nntpd. The nntpd will sign the final message.

`Key` is a public key if sent from the nntpd to the frontend. The nntpd will verify the message and only send messages with valid signatures.

## Objects

socket: tell the nntpd to use the following socket file to send objects to, this is ONLY sent by frontends and MUST be the first object sent.
```json
{
  "Please": "socket",
  "Socket": "frontend.sock"
}

```

article: This represents a post made to Overchan. There may be extra fields.
```json
{
  "Please": "post",
  "MessageID": "<somearticle@srnd.tld>",
  "Newsgroup": "overchan.test",
  "OP": true,
  "Reference": null,
  "Name": null,
  "Posted": 1394680817, 
  "Sage": true,
  "Key": "somehugeEd25519KeyAsHex",
  "Subject": "This is an example post",
  "Comment": "This is an example message.\nPlease no HTML, let the frontend mark it up.",
  "Files": [{file}, {file}]
}
```

file: This represents a file. data is base64. Image saving is handled by the frontend.
```json
{
  "Mime": "image/png",
  "Extension": ".png",
  "Name": "dank meme.png",
  "Data": "AAAA...."
}
```

sync: request all posts for ever newsgroup in an array. these posts will be sent via the socketfile given in the socket message. if `newsgroups` is null, send for every newsgroup. This is sent from frontends only, the nntpd will NEVER send this.

aka: the behavior of sync is "give me new posts you didn't send me already and subscribe me to new ones in this newsgroup"

```json
{
  "Please": "sync",
  "Newsgroups": ["overchan.random", "overchan.test"]
}
```

delete: This represents a deletion. There are two types: file only and message. If you're deleting an OP, the entire thread should be deleted along with all files regardless of the file only parameter. if `local` is true, do not propagate the delete request.
```json
{
  "Please": "delete",
  "ID": "<somearticle@srnd.tld>",
  "Reason": "shitposting",
  "FileOnly": true,
  "Local": true,
  "Key": "somehugeEd25519KeyAsHex"
}
```

lock: This represents a thread lock/unlock request. Request other frontends lock/unlock the thread with OP given id. If locked is true, the thread is to be locked, if false the thread should be unlocked.
```json
{
  "Please": "lock",
  "ID": "<somearticle@srnd.tld>",
  "Reason": "shitposting",
  "Locked": true,
  "Key": "somehugeEd25519KeyAsHex"
}
```

sage: This represents a bump lock request. Request other frontends prevent this thread from being bumped again
```json
{
  "Please": "sage",
  "ID": "<somearticle@srnd.tld>",
  "Reason": "shitposting",
  "Key": "somehugeEd25519KeyAsHex"
}
```

stick: This represents a stick thread request. Request other frontends sticky a thread given post id of OP
```json
{
  "Please": "stick",
  "ID": "<somearticle@srnd.tld>",
  "Reason": "dank",
  "Key": "somehugeEd25519KeyAsHex"
}
```