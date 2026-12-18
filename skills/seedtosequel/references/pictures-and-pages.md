# Pictures, files and pages for readers

## Pictures
- A canon entry can show a portrait or a 3D model, a chapter a header picture, a book a cover, a series a picture: ones the author already has.
- An image the author attaches goes where they say, with canon_picture or chapter_picture upload (an https address or base64); a cover goes in with update_book. With no file, upload gives a link they open to upload one themselves.
- A map, family tree or timeline you draw as a diagram is kept with add_image.
- A GLB or VRM model uploads like an image; it shows once the author sets its view in the app.

## Files
- A bible, research or notes as PDF, DOCX or a spreadsheet: add_file keeps it, read_file reads it a stretch at a time or finds a phrase; cite the page.

## Pages for readers
- get_author_page shows the author's site; update_page and update_book change it. publish_character puts a character page in the book's reader companion, its facts by chapter so a reader sees only what they've reached. Publishing is public: only when the author asks.

## History
- "What did I change", "bring back Tuesday's version": get_history, then undo to that version. Undo is a new revision: nothing is lost.
