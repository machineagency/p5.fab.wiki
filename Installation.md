To use p5.fab, you can use the [p5.js web editor](https://editor.p5js.org/) or set up a local installation. The former is the quickest & easiest way to get started; the latter is nice if you already have a preferred text editor or desire more flexibility in your coding environment. If you're unsure, I recommend starting with the Web Editor!

This library relies on WebSerial support, and therefore is only supported on [Google Chrome](https://www.google.com/chrome/) at this time (see Dependencies below).

## Option 1: p5.js Web Editor

**IMPORTANT:** If you're using the [p5.js Web Editor](https://editor.p5js.org/), be sure to sign up or log in before continuing so that you can save your progress. If you sign up or log in later on, _you will lose previous progress_!

Add a new file to the web editor by opening the Sketch Files Dropdown Menu on the left-hand side, and then selecting Create File; we suggest naming the file p5.fab.js. Copy-paste the contents of the [p5.fab.js](https://github.com/machineagency/p5.fab/blob/main/lib/p5.fab.js) library file. Navigate to index.html and add the path to your new file to the `<head>` tag:

`<script src="p5.fab.js"></script>`

## Option 2: Local Installation

Download the [p5.fab.js](https://github.com/machineagency/p5.fab/blob/main/lib/p5.fab.js) library file and add the path to the `<head>` tag of your index.html file:

`<script src="p5.fab.js"></script>`

Note that you will need to run a local server as well.


## Dependencies

This library relies on serial communication for your printer and p5 to talk. The easiest option is to use [p5.WebSerial](https://github.com/yoonbuck/p5.webserial), which will only work in the Chrome Browser. Regardless of your installation choice, add the following line to the `<head>` tag of your index.html file to use p5.WebSerial:

`<script src="https://unpkg.com/p5-webserial@0.1.1/build/p5.webserial.js"></script>`