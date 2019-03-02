This is how to compile PDFKit into a single `pdfkit.js` file for use in the browser with `<script>` tags. These instructions are for Windows and OSX. It is similar in other operating systems.

1. Install NodeJS from https://nodejs.org/en/download/.

2. Open command line (Windows+R).

3. Install dependencies with NodeJS:

       npm install browserify brfs

4. You can install the latest release:
   
       npm install pdfkit  

   Or the latest version from the official repository:

       npm install https://github.com/devongovett/pdfkit/tarball/master

   Or you can use a specific Github branch: (replace USERNAME and BRANCHNAME)

       npm install https://github.com/USERNAME/pdfkit/tarball/BRANCHNAME

6. Compile PDFKit into a single javascript file with Browserify:

    For Windows:

       node_modules\.bin\browserify --standalone PDFDocument node_modules\pdfkit\js\pdfkit.js > pdfkit.js

    For OSX:

       node_modules/.bin/browserify --standalone PDFDocument node_modules/pdfkit/js/pdfkit.js > pdfkit.js

7. The compiled file named `pdfkit.js` will be created in the folder where the commands were executed
8. Link the compiled file using a script tag. The `PDFDocument` identifier will be defined in the global scope (window)

**Note** when using PDFKit in the browser you will not have access to the local filesystem, so when adding images etc. to a PDF document you will need to fetch them via AJAX as an ArrayBuffer, otherwise you will get `fs.readFileSync is not a function` errors. An example of how to do this can be found [here](https://jsfiddle.net/rkolasie/6xxmLa38/).