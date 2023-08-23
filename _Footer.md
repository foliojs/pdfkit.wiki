 > to build on Linux (I tested on Ubuntu 23.04 Lunar Lobster), follow two extra steps before building 

1. I had to npm install 'iconv-lite' module. Its a dependency actually. 
   > npm install iconv-lite
   
2. change the backslashes to forward slashes, I actually spent some time on this annoying bug tbh
   > npx browserify --standalone PDFDocument node_modules/pdfkit/js/pdfkit.js > pdfkit.js

