The `PDFDocument` takes some options when initializing. 

```javascript
var doc = new PDFDocument({
  size: 'legal',
  layout: 'landscape' // default is portrait
});
```

Other size options include `letter`, or you can use an array to specify dimensions. A list of available size options can be found [here](https://github.com/foliojs/pdfkit/blob/b13423bf0a391ed1c33a2e277bc06c00cabd6bf9/lib/page.coffee#L72-L122)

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