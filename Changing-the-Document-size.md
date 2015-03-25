The `PDFDocument` takes some options when initializing. 

```javascript
var doc = new PDFDocument({
  size: 'legal',
  layout: 'landscape' // default is portrait
});
```

Other size options include `letter`, or you can use an array to specify dimensions.

```javascript
var doc = new PDFDocument({
  layout: 'landscape',
  size: [200, 350] // a smaller document for small badge printers
});
```

You can also change the default margin
```javascript
var doc = new PDFDocument({
  margin: 50 // defaults to 72, which is an inch on a 72 pixels per inch document
});
```