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