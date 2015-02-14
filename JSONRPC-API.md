The following items can be used in multiple requests:

# SRNdv2 JSONRPC API (draft)

## Objects
article: This represents a post made to Overchan.
```json
{
  "id": "42e64d357a",
  "newsgroup": "overchan.test",
  "op": true,
  "thread": null,
  "frontend": "overchan.example",
  "name": null,
  "sage": true,
  "subject": "This is an example post",
  "comment": "This is an example message.\nPlease no HTML, let the frontend mark it up.",
  "files": [{file}, {file}]
}
```
(If these is a thread, "op" will be `false` and "thread" will be the `id` of the thread.)

file: This represents a file. data is base64. Image saving is handled by the frontend.
```json
{
  "mime": "image/png",
  "extension": ".png",
  "name": "dank meme.png",
  "data": "AAAA...."
}
```

please-delete: This represents a deletion. There are two types: file only and message. If you're deleting an OP, the entire thread should be deleted.
```json
{
  "id": "42e64d357a",
  "fileonly": true
}
```

Your frontend should keep two message queues open: one for listening to new posts (`new_post`), and the other for sending commands.
## Command list
**sync** _newsgroup_ - If the frontend went offline, this requests all posts that nntpd knows about on a certain newsgroup to be sent again as `new_post`. The frontend should delete all posts on a newsgroup first.

**syncall** - Same as sync except for every single post nntpd knows about.

**delete** - Command like `[{please-delete}, {please-delete}, {please-delete}...]`

**post** - Frontend received a post and verified it via CAPTCHA. Please write this to NNTPd and sync it across Overchan. Command like `[{article}]`. Confirm by echoing the post back into the `new_post` queue.

**create-newsgroup** _groupname_ _key_ - Like 8chan, users can make their own boards. They auth via http://anonet2.biz/Overchan.html#Signatures and get a login on the frontend. They can send **delete** requests afterwards. Their key should be respected across frontends as the owner of a newsgroup.