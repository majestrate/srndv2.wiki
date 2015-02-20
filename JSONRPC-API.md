# SRNdv2 JSONRPC API (Draft 4 not ready Yet)

Objects are sent via socket files delimited by `<LF>.<LF>` aka `'\n.\n'`

If `key` is set to null don't sign or verify

`key` is a secret key if sent from the frontend to the nntpd. The nntpd will sign the final message.

`key` is a public key if sent from the nntpd to the frontend. The nntpd will verify the message and only send messages with valid signatures.

## Objects

socket: tell the nntpd to use the following socket file to send objects to, this is ONLY sent by frontends and MUST be the first object sent.
```json
{
  "please": "socket",
  "socket": "frontend.sock"
}

```

article: This represents a post made to Overchan.
```json
{
  "please": "post",
  "id": "<somearticle@srnd.tld>",
  "newsgroup": "overchan.test",
  "op": true,
  "thread": null,
  "frontend": "overchan.example",
  "name": null,
  "sage": true,
  "key": "somehugeEd25519KeyAsHex",
  "subject": "This is an example post",
  "comment": "This is an example message.\nPlease no HTML, let the frontend mark it up.",
  "files": [{file}, {file}]
}
```

file: This represents a file. data is base64. Image saving is handled by the frontend.
```json
{
  "mime": "image/png",
  "extension": ".png",
  "name": "dank meme.png",
  "data": "AAAA...."
}
```

sync: request all posts for ever newsgroup in an array. these posts will be sent via the socketfile given in the socket message. if `newsgroups` is null, send for every newsgroup. This is sent from frontends only, the nntpd will NEVER send this.
```json
{
  "please": "sync",
  "newsgroups": ["overchan.random", "overchan.test"]
}
```

delete: This represents a deletion. There are two types: file only and message. If you're deleting an OP, the entire thread should be deleted along with all files regardless of the file only parameter. if `local` is true, do not propagate the delete request.
```json
{
  "please": "delete",
  "id": "<somearticle@srnd.tld>",
  "reason": "shitposting",
  "fileonly": true,
  "local": true,
  "key": "somehugeEd25519KeyAsHex"
}
```

lock: This represents a thread lock/unlock request. Request other frontends lock/unlock the thread with OP given id. If locked is true, the thread is to be locked, if false the thread should be unlocked.
```json
{
  "please": "lock",
  "id": "<somearticle@srnd.tld>",
  "reason": "shitposting",
  "locked": true,
  "key": "somehugeEd25519KeyAsHex"
}
```

sage: This represents a bump lock request. Request other frontends prevent this thread from being bumped again
```json
{
  "please": "sage",
  "id": "<somearticle@srnd.tld>",
  "reason": "shitposting",
  "key": "somehugeEd25519KeyAsHex"
}
```

stick: This represents a stick thread request. Request other frontends sticky a thread given post id of OP
```json
{
  "please": "stick",
  "id": "<somearticle@srnd.tld>",
  "reason": "dank",
  "key": "somehugeEd25519KeyAsHex"
}
```