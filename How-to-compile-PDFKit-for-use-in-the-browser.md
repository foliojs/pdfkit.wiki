This is how to compile PDFKit into a single `pdfkit.js` file for use in the browser with `<script>` tags. These instructions are for Windows and OSX. It is probably similar in other operating systems.

1. Install NodeJS from https://nodejs.org/en/download/.

2. Open command line (Windows+R).

3. Install dependencies with NodeJS: 

       npm install browserify coffeeify brfs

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