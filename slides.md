---
marp: true
theme: nh-theme
header: ""
footer: "CouchDB and PouchDB - FOSDEM 2026"
---
<!-- _class: invisibleFragments -->
<!-- _footer: "" -->

# Get to know local-first pioneers PouchDB & CouchDB — Offline without CRDTs!
- ## Hi everyone! 👋
- ### Alex Feyerke, Neighbourhoodie, Berlin

---

## CouchDB and PouchDB

* **CouchDB** 
  * Non-relational, document-based database 
  * Extremely good at syncing data around and doing all the things this track is interested in
  * Built in Erlang and runs on the server
* **PouchDB** 
  * is CouchDB’s JavaScript implementation
  * Runs in the browser

---

## CouchDB and PouchDB
* They can talk to each other, and together, they are excellent technologies for building (web) apps that are:
  * sync-engine based
  * offline-capable
  * collaborative
  * with real-timeish capabilities

<!--
This slide is where the demo begins.

If the demo fails for whatever reason, skip the next slide (which you would normally switch to after a successful demo) and continue with the slides.
-->

---
# Thanks! 👋
##

## couchdb.apache.org
## pouchdb.com

## neighbourhood.ie 

---

# We’ll start with PouchDB.

- we’ll go to https://pouchdb.com/ and open the dev tools
- Get ourselves a local PouchDB instance

```js
var db = new PouchDB('mydb');
```

---

## Adding data
For the purposes of this demo we’ll be filling this database with furry animals.

```js
await db.put({
  "_id": "badger",
  "type": "animal",
  "food": "berries"
})
```

<!-- 
In PouchDB and COuchDB, all data is JSON, so we have some keys, some values, and some keys are special, they start with an underscore. `_id` is, predictably, the unique ID of the document, and since we're only going to have one badger, this is fine.

The most straightforward method of *getting* a document from PouchDB is by its `_id`:
-->
---

## Retreiving data

```js
let currentBadger = await db.get('badger')
```

```JSON
{ "type": "animal",
  "food": "berries",
  "_id": "badger",
  "_rev": "1-c9eff79ff1f3efa21c1c3c7790fbe2fa"}
```

<!--

Now the badger has a key we didn't put there: `rev`.  Revisions consist of two parts:
1. before the dash: an incrementing counter that shows us the how-many’th update of this particular document this is
2. after the dash: a hash of this document revision’s content.

we’ll get into revisions more later. For now, know that all documents have one. Even our badger.

Let’s add some more animals, but instead of adding them one by one, we’ll add them together:

-->
---

## Storing mutliple documents

```js
await db.bulkDocs([
  {"_id": "ferret", type: "animal", food: "blooood"},
  {'_id': 'weasel', type: "animal", food: 'weasel food'},
  {"_id": "pangolin", type: "animal", food: "worms"}
])
```

<!-- 
Doc writes are atomic, and all this does is send multiple atomic updates at the same time, they are handled individually:
-->
---

```JSON
[{
  "ok": true,
  "id": "ferret",
  "rev": "1-741a0b206f79ee246ee5e4e3d0a1f534"
},{
  "ok": true,
  "id": "weasel",
  "rev": "1-6e227ee9c21ddea7fe4bdee4ed97a787"
},{
  "ok": true,
  "id": "pangolin",
  "rev": "1-e0b91b595058ca592185c523330453f3"
}]
```
<!--
Cool. So how many animals do we have now?
-->
---
## Fetching multiple documents
```js
await db.allDocs({include_docs: true})
```

![bg 89%](allDocs_table.png)

<!--
One of the many ways to get data out of PouchDB.

Alright, that covers writing and reading.

Let’s see how you could easily power your UI with PouchDB. Pouch and Couch provide an event emitter called a changes feed. This will fire an event whenever a document in the database changes. We can attach a changes listener to our _local_ PouchDB and react to the changes that come in.

 -->

---

## Listening to the changes feed

```js
const changes = db.changes({
  since: 'now',
  live: true,
  include_docs: true
}).on('change', function(change) {
  console.log('Changes feed event:', change)
})
```
<!--
Let’s trigger this next. We haven’t seen how updates are done yet. Maybe we’ve found out that badgers eat more stuff than we previously thought, so let’s edit the `food` value:
-->

---
```js
await db.put({"_id": "badger", type: "animal", food: "berries and müsli"})
```

![w:1140px](409_conflict.png)

<!--
So PouchDB complains in an interesting way, with a **http status code**! hm, we didn’t make any network requests, why is this?
- couchdb is an http server, and all data and all db functions are reachable via http
- pouchdb is an implementation of couchdb, and can also be a client library for couchdb, so for consistency, it behaves the same way

But _why_ is there a conflict?

Well, couchdb has a concept of _history_ with its document revisions. And when you make an update, it wants to know _which_ revision you want to update. So let’s re-use our badger from before, because that already had a revision. The easiest way is to destructure our poor badger and just update keys selectively:
-->
---

## Updating documents

```js
let response = await db.put(
  {...currentBadger, 
  food: 'berries and burgers and müsli'
  }
)
```

<!--
Aha! That worked, and the changes feed fired and showed our update! Let’s see… the rev changed! We’re at revision 2 now. Nice.

Ok, next up: **LET’S SYNC SOME DATA!** Let’s connect this local PouchDB to a remote CouchDB. In this example, the CouchDB is running locally on this machine, but it could be anywhere.

[CouchDB and PouchDB support multi-primary replication, meaning you can connect several databases via replication and they’ll eventually be consistent with each other. You can also do partial or filtered replications, as you like. The big selling point here is that these networks of databases can be partitioned, meaning the individual databases can be disconnected from each other. The individual databases are still fully functional, and will sort themselves out between each other automatically once they reconnect.]
-->
---
## Syncing data between a local and a remote DB

```js
try {
  const replication = db.sync('http://admin:admin@127.0.0.1:5984/mydb', {
      live: true,
      retry: true
  }).on('change', function (change) {
    console.log('replication change:', change)
  })
} catch (error) {
  console.log('Could not start replication', error)
}
```
<!--
This is a bidirectional replication which is `live`, meaning it’s ongoing and not a one-off, and `retry` is true, meaning it will attempt to reconnect periodically if the network connection goes away.
-->
---

## PouchDB talks to CouchDB

![bg 90%](replication_404s.png)

<!-- 
So, first off, there’s a bunch of errors. Why? Well, Pouch and couch communicate via http, and if pouchdb wants to know about a thing that doesn’t exist yet, it’ll get a 404. Nothing to worry about.

Secondly: all our local data has just been synced to the remote db, so let’s go and look at CouchDB’s built-in admin tool.
-->
---

![bg contain](fauxton_small_zoo.png)

<!--
Nice, our cute animals have arrived. Let’s make an **edit**!

--->

---

![bg contain](ferret_pre_edit.png)

---

![bg contain](ferret_post_edit.png)

<!-- 
And of course that already got synced back to the client. And our local changes feed listener now reacts to this remote change arriving in our client! No extra code!
-->
---

![bg 90%](ferret_sync_and_change.png)
<!--
Mext, Let’s go OFFLINE
-->
---

So now we take the client offline…

![bg 80%](lets_go_offline.png)

<!--
Now, if we write our app’s code to only ever talk to the local DB and not the remote one, everything will just keep working. Let’s add an otter:
-->
---

## Offline writes

```js
await db.put({
  "_id": "otter",
  "type": "animal",
  "food": "clams"
})
```

☝️ This just works, online or offline 🎊

<!-- 
Sweet. Let’s delete the pangolin. Not furry enough. Now, in a distributed database like ours is now, we can’t just completely remove a document, since it would just get replicated back into existence once we reconnect to other databases that still have a copy of the pangolin. Instead, we just **mark** docs as deleted, so the deletion can also be replicated around. In essence, deletions are just updates as well.
-->
---

## Offline deletions

We can delete a record by adding `_deleted: true` to it.

```js
let pango = await db.get('pangolin')
await db.put({
  ...pango,
  "_deleted": true
})
```

<!--
And the changes feed log explicitly tells us that this was a deletion.
-->

---

## Easily build offline-capable apps

* Works offline seamlessly
* Users don’t need to care about connectivity
* Neither do devs
* CouchDB’s and PouchDB’s replication features do the heavy lifting

<!--
But all of this means that we can very easily build apps that can seamlessly work online or offline without the end user or the developer having to care much about their connectivity status. As long as our code doesn’t make any network requests and only talks to the local PouchDB, we don’t need to to any extra work to make this possible. CouchDB’s and PouchDB’s replication features will do all the heavy lifting for us in the background.

On to the fun bit! Let’s do some **conflicting offline writes**. still offline with our browser, find our badger, and change its diet once again:
-->

---
## Offline writes: creating conflicts

```js
let currentBadger = await db.get('badger')
let response = await db.put({
  ...currentBadger, 
  "food": "berries and müsli and leaves and ramen noodles"
})
```

So our client-side badger likes Ramen…
<!--
As expected, that worked. Now off to the CouchDB, to *also* change the badger’s diet:
-->
---

![bg contain](badger_fauxton_pre.png)

<!--

and our server-side badger likes deep fried mars bars
-->

---

![bg contain](badger_fauxton_post.png)

<!--
That also worked. There are now **two parallel revisions of our badger**. Which one is the real one? Time will tell. For now, he’s Schrödingers Badger.

And now we **reconnect** the client. We see a push and eventually a pull. The two databases have sorted themselves out and reached a consistent state. So which Badger do we have now?
-->
---

![bg 90%](badger_conflict.png)

<!-- 
One of the versions was deterministically picked as the winner, but the other version didn’t get overwritten or lost: it lives on, behind the conflicts button:
-->
---

![bg 90%](badger_conflicts_view.png)

<!--
It’s still there for you to decide what to do with. Of course you can also find aout about and fetch conflicts via HTTP or PouchDB.

With many other local-first solutions, quite a lot of your work will involve just getting to this point, and then you’re often forced to add a bunch of abstractions in between your sync layer and your actual data, because a lot of other systems can’t handle arbitrary data structures natively. With CouchDB and PouchDB, the conflict handling doesn’t care about what your documents look like or what datatypes they contain. Plus, the data is always human-readable JSON, in flight, at rest, anywhere. 

So:
-->

---

## What did we see?

* Syncing
* Offline capable
* Conflict-aware
* Real-timey
* We did not write *a single line of code* to get any of this
* All we did is invoke a few library methods

---

## Recap on CouchDB and PouchDB

* **Open-Source** Apache Foundation projects
* **Open standards**, no lock-in: HTTP and JSON
* **Multi-primary replication**
* Store **human-readable state**, not operations or transactions
* **Conflict-aware** transport and storage
* **Works with any data structure**
* No auto-resolution magic, **you** decide how to handle conflicts

---

## Recap on CouchDB and PouchDB

* **Fewer deps:** No ORMs or libraries needed
* CouchDB hosts its own **admin UI**
* Powerful **querying** and **full-text search** built into CouchDB
* CouchDB includes **user management** and **auth**, and can even store **binary data**
* In short: CouchDB and PouchDB are **awesome**

<!--
In short: CouchDB and PouchDB are awesome, we love them, and with them, we’ve built a bunch of amazing stuff for clients all over the world in the past decade.

Come talk to Jan and me about this, we’re friendly *and* we have stickers :D

Thanks!
-->

---

# Thanks! 👋
##

## couchdb.apache.org
## pouchdb.com

## neighbourhood.ie 