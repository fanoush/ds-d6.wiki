Espruino device can run native code dynamically from binary data array. The easiest way to generate such binary data in proper format is to use inline C compiler as described here https://www.espruino.com/InlineC

This allows you to develop and test quickly and interactively even low level C code without building and uploading full native application. 

Espruino website hosts InlineC compiler service for official boards only, however you can run your own version quite easily and even with additional features enabled.

### Running locally

The source is hosted on github https://github.com/gfwilliams/EspruinoCompiler so check its README.md and try something like this with nodejs and [ARM compiler](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm) in path.

```
git clone https://github.com/gfwilliams/EspruinoCompiler
cd EspruinoCompiler
npm install
node server.js
```

Then go to web IDE https://www.espruino.com/ide/ and configure it as per README ( set Communications / JavaScript Compiler URL to http://localhost:32766) and try some example from https://www.espruino.com/InlineC

#### Patch needed 

If you have it correctly setup it will fail for you for two reasons but you should still see in console of EspruinoCompiler some output. To get it really running you need to:

- Enable CORS headers so that `https://www.espruino.com/ide/` can call `http://localhost:32766` (can be also fixed by running IDE locally too)
- Disable check for official boards

And also for better functionality you can:

- enable compiler options tuned for your board CPU e.g. NRF52832 has Cortex M4 with hardware floating point 
- enable C preprocessor so that commands like `#define` work.

For that you can apply [this patch](https://gist.github.com/fanoush/fa340b43aa2bf5e3881fa7a7f6e6f14b) or do those changes in `server.js` and `compile.js` files by hand.

### Advanced examples of Inline C

#### fast hardware floating point math

- https://gist.github.com/fanoush/1efde25636cd62a82a857cf8b6a5c86f
- https://gist.github.com/fanoush/9227640a869d78d69a799276dff0fb71

#### display driver using nrf52 hardware SPI with DMA

- https://gist.github.com/fanoush/3dede6a16cef85fbf55f9d925521e4a0


 