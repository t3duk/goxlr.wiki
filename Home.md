# GOXLR JS

Welcome to the documentation for GOXLR JS. This is a simple JavaScript wrapper which uses the GoXLR Utility API running on your local machine.

## Privacy

It would be against the law for us to collect any data from you, and we don't want to. Therefore, we don't. All data is stored locally, and is not sent anywhere. We don't even have a server to send it to. This means your serial number is safe.

## Standards

As of `v1.2.0` you can customize the IP address and port of the GoXLR Utility Instance. To do this, when initialising your instance, use this code:

```js
const goxlrInstance = new goxlr('127.0.0.1', 14564);
```

*Providing an IP and port is not required and therefore optional. Just note, without providing parameters it will use the default `127.0.0.1` and `14564`.*

## Support

If you need any help, join the [Discord Server](https://discord.gg/sRUAVXKeyk) and give me a ping @t3d.uk. I'll be happy to help. If you find a bug, please open an issue on the [GitHub Issues](https://github.com/teddybrine/goxlr-js/issues) page.

## Installation

To install GoXLR JS, simply run `npm i goxlr@latest` in your project directory.

## Initialization

To use all features of GoXLR JS, you will need to imitate a GoXLR Instance. This is done by using the following code:

```js
const { goxlr } = require("./goxlr");
const goxlrInstance = new goxlr();
```

All functions should be ran asynchronously. Top Level Async Functions isn't supported in NodeJS unless a module.

```js
(async () => {
    // Function Code here
})();
```

### Example

```js
const { goxlr } = require("./goxlr");
const goxlrInstance = new goxlr();

(async () => {
    goxlrInstance.setVolume("Mic", 100)
})();
```

## General Commands

```js
getStatus()
```

This command, will eventually, return the GoXLR status. **I'm still working on it.**

```js
ping()
```

This command, will eventually, return the GoXLR ping. **I'm still working on it.**