---
layout: post
title: "What Gets Returned When a Key Doesn't Exist? node-cache vs ioredis"
category: done
lang: en
ref: nodecache
---

- For fast in-memory retrieval, the two main options are node-cache and Redis (via ioredis).
- They seem interchangeable, but they return different values when a key doesn't exist.
- [Comparison: node-cache vs Redis cache](https://www.c-sharpcorner.com/blogs/difference-between-node-cache-and-redis-cache)

---
## When the key is missing:
## > node-cache: undefined
## > ioredis: null
---

### Why node-cache?
- Used as a temporary fallback during brief network outages.
- Set a short TTL since network outages are usually short-lived.

### Why Redis?
- Same fast retrieval as node-cache.
- Requires a network connection (since Redis isn't on the same machine in this case).

```js
const nodeCache = require('node-cache');
const cache = new nodeCache({stdTTL:2});

function setConfig(callback) {
    cache.set('config','sea', (err, res) => {
        callback(err, res)
    })
}

function getConfig(callback) {
    cache.get('config', function(err, value) {
        callback(err, value)
    });
}

setConfig((err, res) => {
console.log(res); //true

getConfig((err, res) => {
    console.log(res); //sea
    })

setTimeout(() => {
getConfig((err, res) => {
    console.log(res); //undefined  <-- key expired
    })
}, 2000)
})
```

```js
const Redis = require('ioredis');
redis = new Redis({host:redis, port:6379})

function store(callback) {
    redis.setex('configsea', 2, 'sea', (err, res) => {
        callback(err, res)
    })
}

function read(callback) {
    redis.get('configsea', (err,res) => {
        callback(err, res)
    })
}

store((err, res) => {
    console.log(err);
    console.log(res); //OK

    read((err, res) => {
        console.log(err);
        console.log(res); //sea
    })

    setTimeout(() => {
        read((err, res) => {
            console.log(err);
            console.log(res); //null  <-- key expired
        })
    })
})
```
