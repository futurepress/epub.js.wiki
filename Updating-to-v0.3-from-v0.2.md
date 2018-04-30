The v0.3 version is a huge clean up of the cruft that has accumulated, brings more options for rendering Epubs, is much better tested and better documented.

Unfortunately there are large breaking changes to the api, but the end result should be much simpler to work with.
The Epub parsing and Rendering have been split, so many of the rendering methods & events are now available on the `Rendition` object instead of on `ePub`. 

Hopefully the notes below will ease the transition, but please file bugs with your upgrade issues (labeled as `v0.3-transition` as they will help add to this document.

## Reader Repo
The reader has moved to it's own repo at: https://github.com/futurepress/epubjs-reader/

Any issues related to reader will be moved over to there asap.

## API Updates

The basic usage hasn't changed much, though you can pass the path to OPF files directly or use a [Webpub Manifest](https://github.com/readium/webpub-manifest)

```js
var book = ePub("url/to/book/package.opf");
```
However you will want to assign the result of `book.renderTo` to a variable as this will be the way of interacting with the rendered book.

```js
var rendition = book.renderTo("area", {width: 600, height: 400});
var displayed = rendition.display();
```

You could also load `npm install -s epubjs` and use it as an es6 module.

```js
import { Book, Rendition } from "epubjs";

let book = new Book("url/to/book/package.opf");
let rendition = new Rendition(book, options);

rendition.attachTo(element);
```

## Views & View Managers

## Events Changes

## v0.4 Roadmap



