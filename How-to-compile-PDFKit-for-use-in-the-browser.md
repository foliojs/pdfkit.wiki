This is how to compile PDFKit into a single `pdfkit.js` file for use in the browser with `<script>` tags. These instructions are for Windows and OSX. It is probably similar in other operating systems.

1. Install NodeJS from https://nodejs.org/en/download/.

2. Open command line (Windows+R).

3. Install dependencies with NodeJS. Coffeeify version must be specified because PDFKit can't be compiled with the latest Coffeify / Coffeescript versions:

       npm install browserify brfs coffeeify@2.1.0

4. - You can install the latest version from the official repository:

         npm install https://github.com/devongovett/pdfkit/tarball/master

   - Or you can use a specific Github branch: (replace USERNAME and BRANCHNAME)

         npm install https://github.com/USERNAME/pdfkit/tarball/BRANCHNAME

6. Compile PDFKit into a single javascript file with Browserify:

    For Windows:

       node_modules\.bin\browserify --standalone PDFDocument --transform coffeeify --extension .coffee node_modules\pdfkit\lib\document.coffee > pdfkit.js

    For OSX:

       node_modules/.bin/browserify --standalone PDFDocument --transform coffeeify --extension .coffee node_modules/pdfkit/lib/document.coffee > pdfkit.js

7. Usually the compiled file can be found at `C:\Users\user\pdfkit.js`.

**Note** when using PDFKit in the browser you will not have access to the local filesystem, so when adding images etc. to a PDF document you will need to fetch them via AJAX as an ArrayBuffer, otherwise you will get `fs.readFileSync is not a function` errors. An example of how to do this can be found [here](https://jsfiddle.net/rkolasie/6xxmLa38/).