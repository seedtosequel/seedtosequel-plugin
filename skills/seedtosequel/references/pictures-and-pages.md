# Pictures, files and pages for readers

## Pictures
- A canon entry has a portrait or a 3D model, a chapter a header illustration, a book a cover, a series a picture. Authors rarely ask for them unprompted: offer one when an entry or chapter they care about has none.
- If your app makes images: canon_picture describe drafts how the entry looks from the canon (chapter_picture describe drafts the scene); make the image from that, then upload it with canon_picture or chapter_picture (an https address or base64). A cover goes in with update_book. Keep a cast consistent by giving your image model the pictures the entries already have.
- If it doesn't: an image the author attaches goes where they say; with no file, upload gives a link they open to upload one themselves. A map, family tree or timeline you can draw as an image is kept with add_image.
- A GLB or VRM model uploads like an image; it shows once the author sets its view in the app.

## Files
- A bible, research or notes as PDF, DOCX or a spreadsheet: add_file keeps it, read_file reads it a stretch at a time or finds a phrase; cite the page.

## Pages for readers
- get_author_page shows the author's site; update_page and update_book change it. publish_character puts a character page in the book's reader companion, its facts by chapter so a reader sees only what they've reached. Publishing is public: only when the author asks.

## History
- "What did I change", "bring back Tuesday's version": get_history, then undo to that version. Undo is a new revision: nothing is lost.
