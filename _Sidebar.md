# GoXLR JS

GoXLR JS is a JavaScript Wrapper for [GoXLR Utility](https://github.com/GoXLR-on-Linux/goxlr-utility) API made by the [GoXLR on Linux Organisation](https://github.com/GoXLR-on-Linux).

# Update to Latest Version

```js
npm i goxlr@latest
```

# Boilerplate Code

```js
const { goxlr } = require("./goxlr");

const goxlrInstance = new goxlr("127.0.0.1", 14564);

(async () => {
  await goxlrInstance.loadProfile("default", true);
  await goxlrInstance.close();
})();
```