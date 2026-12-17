# Universal_Pdf_Data_Extractor
eb app (ready for GitHub Pages) to extract book metadata—Title, Author, ISBN, Binding, Publisher, and Weight—from multi-format PDFs into Excel (.xlsx) using Gemini AI and a self-learning local pattern memory.
A lightweight, serverless single-page web application designed to be hosted directly on GitHub Pages. It extracts structured book metadata from PDFs that arrive in varying layouts—such as catalogs, invoices, or packing slips—and exports the results into an Excel (.xlsx) spreadsheet.

Key Features
GitHub Pages Ready (index.html): Runs completely in the browser with no backend server or build step required.

Target Metadata Extraction: Extracts Title, Author, ISBN, Binding, Publisher, and Weight from uploaded PDFs.

AI-Assisted Extraction: Uses Gemini AI structured JSON output to analyze and understand unstructured or shifting PDF formats.

Self-Learning Pattern Memory: Lets you select text/labels in the raw text inspector to save format rules locally (localStorage) and export/import learned rules as JSON.

Excel Export: Generates a downloadable .xlsx workbook containing both the extracted book records and learned rules.

Tech Stack
HTML, CSS & JavaScript (single-file web app)

PDF.js for client-side PDF text extraction

SheetJS (xlsx) for Excel workbook generation

Gemini API for AI-powered PDF analysis and extraction
# Universal Book Catalog & Amazon Enrichment Studio (v3)

## What's New in v3 (Power / Internet Drop & Resume Support)
- **Server Checkpoint (`progress_checkpoint.json`)**: Every completed ISBN, PDF book, or link-harvested book is saved atomically right away so power cuts or internet drops do not wipe prior progress.
- **Browser Auto-Backup (`localStorage`)**: Extracted table rows are automatically backed up in your browser.
- **Resume From Checkpoint Button**: Click **Resume From Checkpoint** after power or internet returns to skip already-saved items and continue from where it stopped.
- **Reset All & Checkpoint**: Clears table rows and deletes `progress_checkpoint.json` when starting a fresh batch.





1. Amazon link working ok lekin ager box set milta hai to box set ke individual Book ko open karo aurni sabhi binding ka data bhi collect karo 
2. Data extraction ke time pe multiple tab open karta hai jise working issue ata hai me chahta hu ki ek hi tab ke sari working kare 
3. Kon se browser pe working karna hai ye option hona chahiye select karne ka 
4. Aur data kon sa nikala na hai ye bhi option hona chahiye jase mere pass isbn hai mere pas sara data bas merko pub date chahiye ya author ar publication date chahiye to iska bhi option hona chahiye 
5. Usps me bhi browser fix mat karo iska option do ki kon sa browser se tracking karna hai aur USPS tracking ko improve karo me traking id dunga tumko un tracking I'd ko 35 ke section alag karna hai aur ek ek section ko copy karna hai aur select browser open karna hai URL search bar me usps search karna hai site open hogi den past karna hai copy section uske bad. Track pe click karna hai kuch second me site status ke sath load hogi merko har traking id ka status chahiye  delevered ho ho gaye unke status me delevered likho aur bagal me delevery date baki sabhi ke status remarks chahiye jase on the way uske just niche remarks hoga wo bhi bas itana hi same output with accuracy ager kisi aur site se la sakte ho free me to wo bhi try kar sakte ho aur ek botton add Kiya tha browser background aur live run karne ke liye mene data add Kiya isbn section me aur us bottom ko on Kiya aur run kar diya thodi der bad progress section me captcha so worked stop likh ke aya to mene browser background bottom ko of kiya but browser nahi dikha to isko improve karo jab man tab hide aur dekh sake is trha setup karo  ye sab update kar ke end to end project do but don't change any previous working update ke alawa  aab end to end project do. Update kar ke 
