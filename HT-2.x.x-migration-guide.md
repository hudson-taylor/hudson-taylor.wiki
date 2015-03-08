# HT 2.x.x migration guide.

The current branch of Hudson-Taylor is 2.x.x and is a complete rewrite, it features numerous upgrades, fixes and features - therefore the old Hudson-Taylor has been **deprecated**.

The following snippets will show you how to upgrade your HT1.x code to HT2.x

---

## Client

### HT1.x

```js

var s = new ht.Services();

s.connect("myServices", new ht.HTTPClient("myService", "localhost", 7001));

s.remote("myServices", "echo", {
  input: "Hello World!"
}, function(err, response) {
  // response -> "Hello World!"
});

```

### HT2.x

```js

var s = new ht.Client();

s.add("myServices", new ht.Transports.HTTP({
  path: "http://localhost:7001/"
});

s.call("myServices", "echo", {
  input: "Hello World!"
}, function(err, response) {
  // response -> "Hello World!"
});

```

## Service

### HT1.x

```js

var server = new ht.Server();

```