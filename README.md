# The Page Binder

Merge, split, convert and create PDFs and images in the browser. Files never leave the device. Light and dark themes.

The site counts which tools get used (anonymous totals only, through the free [Abacus](https://jasoncameron.dev/abacus/) counter). The owner sees them at `/admin`.

Live: https://pdf.hk721.com/

## Merge
- PDFs, JPG, PNG, WebP and iPhone HEIC photos; drop or pick whole folders, including folders inside folders
- Many files are read at once, so large batches load several times faster
- Page size: original, same as first page, A4, Letter, A3, A5, Legal, with orientation, margin, fit or fill, and background colour
- 1, 2, 4, 6 or 9 images per page, with optional captions (file names)
- Live preview on every card, plus a full-page preview of the merged result
- Watermark (text or logo, repeated, centred or in a corner), header, footer and page numbers in four styles
- Cover page with title, subtitle and logo
- Per-page editing: crop, brightness, contrast, colour, auto enhance, background removal (people and clothing), text and signatures
- Edit text: click words on a PDF page and change them, written with the PDF's own embedded font (letters the font lacks are drawn with a similar font)
- Select many cards to rotate, move or delete; sort by name or date; undo
- Compression levels and an optional size limit
- Password protection and searchable text (OCR: English, Hindi, Gujarati)
- Download as PDF, JPG or PNG; share on supported phones
- Presets and automatic recovery of unsaved work

## Split
- Save pages as PDF, JPG or PNG
- Select page ranges such as `1-5, 8, 10-`, and save one file per page, per range or every N pages

## Convert
- Images to PDF, PDF to JPG or PNG (shortcuts into Merge and Split)
- Sign and fill: type into PDF forms (text, tick boxes, choices, dropdowns) and lock them; add a signature (draw, type or photo), initials, text, dates, ticks and crosses anywhere; signatures saved in the browser for next time; Hindi and Gujarati text supported
- Mark up: highlight, underline or strike out text (snaps to the words; drag a box on scanned pages), pen and see-through marker, boxes, circles, arrows and sticky notes, with undo and redo; saved as real PDF comments that Acrobat, Edge, Chrome and Preview can edit, or fixed into the page
- Redact: drag across words or draw boxes, or find every match of a name, word, phone number, email, Aadhaar, PAN or long number at once; pages with boxes are redrawn as pictures with the boxes burned in (the rest of their text stays searchable), form fields, comments and tags on them are removed, unused objects are deleted from the file, and author, title, attachments and scripts can be stripped too
- Compare: two versions side by side with added, removed and changed words highlighted (line-then-word Myers diff), pages without text compared by their pixels, pages only in one file flagged, a clickable list of changes, scrolling together, and a marked copy of the new PDF with each change as a comment
- Crop: drag a crop box (same on every page or page by page), trim white edges automatically, change pages to A4, A5, A3, Letter, Legal or a custom size (fit or fill, any orientation), and add margins with an extra binding-side gutter; all, odd, even or chosen pages; a plain crop keeps pages untouched (only their visible box changes) and resizing keeps them as vector content
- Extract images: every picture inside a PDF as PNG (exact, transparency kept) or JPG, skipping tiny icons and repeats, one file or a ZIP
- Add or remove password: unlock a PDF with its password (AES-256, AES-128, RC4), remove restrictions from a PDF that opens without one, or add a password; uses @cantoo/pdf-lib
- Summary & questions: summaries, key points and answers about a PDF in English, Hindi or Gujarati, with Chrome's built-in on-device AI (free, nothing leaves the device) or, if the visitor chooses, Claude (claude-opus-5-5) with their own Anthropic API key; then the PDF is sent to Anthropic, the key is kept only in the browser, and the PDF is cached for follow-up questions
- Compress PDF shortcut on Convert, opening Merge with compression on
- Scan to PDF: photograph paper with a phone; corners found automatically (or dragged), pages straightened, shadows lifted; clean colour, black and white, grey or original; A4, Letter or photo size; send to Merge for OCR, compression or a password
- Word, Excel and PowerPoint to PDF (.docx, .xlsx, .xls, .csv, .pptx), made on the device: Word pages keep their size, headers and footers; spreadsheets fit the page width with the header row repeated; slides keep their size; English text stays searchable; Office files dropped into Merge are converted automatically
- PDF to Word (.docx) and PDF to Excel (.xlsx): paragraphs, headings, bold and italic, pictures and tables rebuilt from the PDF text; table borders used to find columns; numbers and amounts become real numbers in Excel; scanned pages and pages with jumbled text read by OCR (English, Hindi, Gujarati)
- Text to PDF: title, page size, font, size, spacing, margins, page numbers; Gujarati and Hindi supported

## Create
- Certificates: built-in design or your own JPG/PNG/PDF template, names typed or imported from CSV/Excel, an optional second column, drag to place the name, one PDF, a PDF per student, or images
- Catalog: product photos with code, name, price and details (fill from CSV/Excel), 1 to 6 per page, cover page, a WhatsApp order QR per product, and tappable WhatsApp links in the PDF
- Invoice, estimate or receipt: 27 currencies (picked from the visitor's region), any tax name (GST, VAT, sales tax; CGST/SGST split in India), discount, delivery, amount in words, and a payment QR from a payment link or a UPI ID
- Price list with section headings, dotted leaders and an optional WhatsApp QR
- QR codes for WhatsApp chats, UPI payments, links or text, as PNG, JPG, PDF or SVG
- Resume / CV: one- or two-column layout, photo, experience and education with bullet points, skills, languages and an extra section; A4 or Letter; the PDF keeps real, selectable text (readable by job sites and hiring software) with tappable email and website links; saved in the browser
- Invitations: elegant or modern look, background photo, A5 card, square post or phone story size, and an RSVP QR (WhatsApp or any link)
- Event tickets: numbered tickets with a check-in QR each, guest names (optional), ticket type and price; printed 4 per page or one file per guest
- Business cards: three layouts, logo, US / EU / Japan sizes, a back with a "save my contact" (vCard) or website QR; print-at-home sheet with crop marks, a print-shop PDF with 3 mm bleed, or PNG images

Works offline after the first visit and can be installed as an app.
