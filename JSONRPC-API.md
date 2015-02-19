# SRNdv2 JSONRPC API (Draft 2.1)

## Objects

### Common Types

article: This represents a post made to Overchan.
```json
{
  "please": "post",
  "id": "42e64d357a",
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
(If these is a thread, "op" will be `false` and "thread" will be the `id` of the thread.)
(If `key` is set to null don't sign or verify)
(If the article is sent from nntpd to frontend `key` is the public key when a valid signature is included otherwise null)
(If the article is sent from frontend to nntpd `key` is the secret key used for signing or null if the post should not be signed)


file: This represents a file. data is base64. Image saving is handled by the frontend.
```json
{
  "mime": "image/png",
  "extension": ".png",
  "name": "dank meme.png",
  "data": "AAAA...."
}
```

### Moderation Types

`key` is a secret key if sent from the frontend to the nntpd. The nntpd will sign the final message.
`key` is a public key if sent from the nntpd to the frontend. The nntpd will verify the message and only call with messages with valid signatures.

please-delete: This represents a deletion. There are two types: file only and message. If you're deleting an OP, the entire thread should be deleted along with all files regardless of the file only parameter.
```json
{
  "please": "delete",
  "id": "42e64d357a",
  "reason": "shitposting",
  "fileonly": true,
  "key": "somehugeEd25519KeyAsHex"
}
```

please-lock: This represents a thread lock/unlock request. Request other frontends lock/unlock the thread with OP given id. If locked is true, the thread is to be locked, if false the thread should be unlocked.
```json
{
  "please": "lock",
  "id": "42e64d357a",
  "reason": "shitposting",
  "locked": true,
  "key": "somehugeEd25519KeyAsHex"
}
```

please-sage: This represents a bump lock request. Request other frontends prevent this thread from being bumped again
```json
{
  "please": "sage",
  "id": "42e64d357a",
  "reason": "shitposting",
  "key": "somehugeEd25519KeyAsHex"
}
```

please-stick: This represents a stick thread request. Request other frontends sticky a thread given post id of OP

```json
{
  "please": "stick",
  "id": "42e64d357a",
  "reason": "dank",
  "key": "somehugeEd25519KeyAsHex"
}
```

Your frontend should have one socket for listening for api calls from the nntpd which used for (`incoming`)

## Command list

### nntpd to frontend

**IncomingPost** _article_ - The nntpd is informing the frontend that there is a new post.

**IncomingModRequest** _modEvent_ - An Incoming moderation event has been received and the post's signature verified by the nntpd. The frontend decides on its own to act on this event based on the public key.

**NewNewsGroup** _ownerPubkey_ _newsgroup_ - A new newsgroup was created by someone with a given public key

### frontend to nntpd

**Hello** _socket_ - CALL THIS FIRST. `socket` is the socket file you are receiving events on.

**Sync** _newsgroup_ - If the frontend went offline, this requests all posts that nntpd knows about on a certain newsgroup or an empty string for every newsgroup. The nntpd will call `IncomingPost` for each post. The frontend should delete all posts on a newsgroup first. 

**ModRequest** _modEvent_ - Send a moderator event. Confirms by nntpd calling `IncomingModRequest`.

**Post** _article_ - Frontend received a post and verified it via CAPTCHA. Please write this to NNTPd and sync it across Overchan. Command like `[{article}]`. confirms by nntpd calling `IncomingPost` with the post.

**NewNewsGroup** _ownerSecretKey_ _newsgroup_ - Request a new newsgroup be created, use the secret key provided by the owner to sign the nntp article sent. Confirms by nntpd calling `NewNewsGroup`.
