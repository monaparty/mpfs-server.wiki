## Get Hash that you want to keep sharing on IPFS.

For this how-to, we assume your hash is `QmS4ustL54uo8FzR9455qaxZwuMiUhyvMcX9Ba8nUH4uVv`.

## Convert MPFS memo hex

Call `https://monaparty-file-share.azurewebsites.net/api/memo_hex/{your hash}`

In this how to, the URL is [https://monaparty-file-share.azurewebsites.net/api/memo_hex/QmS4ustL54uo8FzR9455qaxZwuMiUhyvMcX9Ba8nUH4uVv](https://monaparty-file-share.azurewebsites.net/api/memo_hex/QmS4ustL54uo8FzR9455qaxZwuMiUhyvMcX9Ba8nUH4uVv)

Replace `{your hash}` at the time you want to share your content.

Your Web browser (or may CLI clients like `curl` if you like) response with 34 bytes hex memo string like `4d5037669b200d7b2b6f5d4ae2bb2e013b495f776791d148f281a6c5e820337ec0f5`

## Send request to the MPFS server

Send the hex memo string got above with some XMP asset to the Monacoin address `MPfs1TK1QcQogLzvH9fMLnKqjdMjgeHyyT`. The owner of this address the owner of MPFS master server. 

## Keep your IPFS server running for an hour or more

Your Monaparty transaction will be bound to the blockchain within 90 seconds (note: best effort. unfortunately sometime more... 30minutes or more).
MPFS server will scanning Monaparty database every 5 minutes, and will pin the hash you added as the hex memo when the server found the memo.

## Check if your content was shared.

`ipfs dht findprovs {your hash}` will help to know the state of sharing. (For this how-to, `ipfs dht findprovs QmS4ustL54uo8FzR9455qaxZwuMiUhyvMcX9Ba8nUH4uVv`).
In case you got 2 or more node as the result, your content will be pinned.

## Lifecycle

In the future, sent XMP you deposit will share storage providers for MPFS. The deposit will be decreased and your content may unpinned after your deposit was 0 XMP.
But as the current status is "Proof of Concept", your content may keep pinned more then you expected.

In the current status is PRE-ALPHA, NO WARRANTY. Enjoy with "Hito-bashira" mind!