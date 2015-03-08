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
  host: "localhost",
  port: 7001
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
server.add("myService", function(s, ready) {
  s.on("echo", s.Object({
    input: s.String()
  }), function(data, callback) {
    callback(null, data.input); // echo data back
  });
});

server.listenHTTP({ port: 7001 });

```

### HT2.x

```js

var service = new ht.Service(new ht.Transport.HTTP({
  host: "localhost",
  port: 70001
}));

service.on("echo", {
  input: s.String()
}, function(data, callback) {
  callback(null, data.input); // echo data back
});

service.listen(function(err) {
  // check for error, obviously
});

```

## Local Service

### HT1.x

```js

var s = new ht.Services();

s.connect("myService", new ht.LocalService("myService", function(s, done) {
  s.on("echo", s.Object({
    input: s.String()
  }), function(data, callback) {
    callback(null, data.input);
  });
});

s.remote("myService", "echo", {
  input: "hello"
}, function(err, response) {
  // response -> "hello"
});

```

### HT2.x

```js

var transport = new ht.Transport.Local();

var service = new ht.Service(transport);

service.on("echo", {
  input: s.String()
}, function(data, callback) {
  callback(null, data.input);
});

var client = new ht.Client();

client.add("myService", transport);

client.call("myService", "echo", "hello", function(err, response) {
  // response -> "hello"
});

```