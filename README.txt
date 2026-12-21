Course Map
==========
A static web page: put this whole folder on any web host (for example GitHub Pages). No server code, no database.

What is in the folder
- index.html: the page.
- pdfjs/: pdf.js 6.5.438 by Mozilla (Apache License 2.0, see pdfjs/LICENSE.txt), copied unchanged from the npm package
  "pdfjs-dist" (legacy/build/pdf.min.mjs and pdf.worker.min.mjs, renamed to .js so every web server serves them correctly).
  It reads a student's study plan PDF inside the student's own browser.
- fonts/: the Archivo font (from the npm package "@fontsource-variable/archivo" 5.3.1) for the page text, and the Arabic
  part of the Rubik font (from "@fontsource/rubik" 5.3.1) for any Arabic text. Both use the SIL Open Font License, see fonts/LICENSE.txt.

Privacy and security
- The PDF is read on the student's device. It is never uploaded. The page loads nothing from other websites.
- The page carries a Content-Security-Policy that blocks it from sending data anywhere (connect-src 'none',
  form-action 'none') and from loading scripts, styles, fonts, images or videos from any other site.
- Ticks are saved in the browser only (localStorage), or only in the open tab when "Shared computer" is turned on.
  If the browser blocks saved data, the ticks are kept only in the open page and the page says so.

Tutorial videos
- The "How to use the map" box has two video buttons. They play these files from the same folder as index.html:
    tutorial-1.mp4  "Download your study plan in Arabic" (get the Arabic PDF from the registration system and upload it)
    tutorial-2.mp4  "How to use the Course Map" (read the map, plan next semester and check your Pearson status)
  Until a file is there, its button says the video isn't ready yet.
- Use MP4 (H.264 video, AAC sound): it plays in every browser. Keep each file under 25 MB, because GitHub's website
  accepts files up to 25 MB when you upload them in the browser. About 2 to 3 minutes at 1080p usually fits; if a file is
  bigger, export it again at 720p or a lower quality.
- The videos are public, like the site. Record with a made-up or blurred study plan: no real student names or IDs.
- Captions (optional): put a .vtt file next to the video and write its name in "vtt" in the VIDS list in index.html.
- The video titles are in the same VIDS list, if you want to change them.
