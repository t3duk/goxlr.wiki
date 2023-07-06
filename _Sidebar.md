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

# Disclaimer

This project is also not supported by, or affiliated in any way with, [TC-Helicon](https://www.tc-helicon.com/). For the [official GoXLR software](https://www.tc-helicon.com/product.html?modelCode=P0CQK) and [official GoXLR Mini software](https://www.tc-helicon.com/product.html?modelCode=P0DI7), please refer to their [website](https://www.tc-helicon.com/).

In addition, this project accepts no responsibility or liability for use of this software, or any problems which may occur from its use. Please read the LICENSE for more information.

GoXLR JS was created by [Ted @ t3d.uk](https://t3d.uk). Thank you to [@JulanDeAlb](https://github.com/JulanDeAlb) for creating the [JSON Command List](https://github.com/JulanDeAlb/GoXLR-Utility.NET/blob/dev/CommandsInJson.json). Thank you to [@FrostyCoolSlug](https://github.com/FrostyCoolSlug) for creating the GoXLR Utility alongside the [GoXLR on Linux Organisation](https://github.com/GoXLR-on-Linux).
