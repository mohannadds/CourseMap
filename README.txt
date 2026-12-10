Course Map
==========
A static web page: put this whole folder on any web host (for example GitHub Pages). No server code, no database.

What is in the folder
- index.html: the page.
- pdfjs/: pdf.js 6.5.438 by Mozilla (Apache License 2.0, see pdfjs/LICENSE.txt), copied unchanged from the npm package
  "pdfjs-dist" (legacy/build/pdf.min.mjs and pdf.worker.min.mjs, renamed to .js so every web server serves them correctly).
  It reads a student's study plan PDF inside the student's own browser.
- fonts/: the Rubik font (SIL Open Font License, see fonts/LICENSE.txt), from the npm package "@fontsource/rubik" 5.3.1.

Privacy and security
- The PDF is read on the student's device. It is never uploaded. The page loads nothing from other websites.
- The page carries a Content-Security-Policy that blocks it from sending data anywhere (connect-src 'none',
  form-action 'none') and from loading scripts, styles, fonts or images from any other site.
- Ticks are saved in the browser only (localStorage), or only in the open tab when "Shared computer" is ticked.
