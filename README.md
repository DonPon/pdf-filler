I want you to propose and generate a complete frontend-only web application. The app must meet the following requirements:

1. Functionality:
   - The user can upload an Excel or CSV file containing a list of clients or providers (fields like name, amount, date, etc.).
   - The user uploads the template of the invoice (.docx)
   - The app generates a PDF receipt for each row in the Excel file.
   - Each PDF must include at least client name, amount, and date.
   - The user can download each PDF individually, or download all PDFs together inside a ZIP file.
   - Everything must run 100% in the browser. No backend, no server, no database.

2. Technology:
   - Pure HTML, CSS, and JavaScript.
   - Use xlsx to parse Excel, pdf-lib to create PDFs, JSZip for ZIP generation, and FileSaver.js for downloads.
   - The app should run locally just by opening the HTML file (no installation).

3. UI/UX:
   - The interface must be clean, modern, fully in English, and use a dark mode theme.
   - Include file upload inputs for Excel or csv.
   - Include file upload for invoice template.
   - Provide buttons for generating PDFs and downloading the ZIP.
   - Include clear status messages or feedback for the user.

4. Code requirements:
   - Provide the complete code: HTML, CSS, JS.
   - Use modular, well-structured and well-commented JavaScript.
   - Optimize performance for large Excel files (hundreds of rows).

5. EXTRA REQUIREMENT:
   - You must also generate **test input files** for me:
       - A sample Excel file (.xlsx) or csv file with at least 5 example rows.
       - A simple Word (.docx) template example (placeholder fields to be filled out should be 1:1 to the fields from the excel, so in the future more fields can be added manually).

6. Output:
   - Provide a full proposal.
   - Provide the complete ready-to-use code.
   - Provide the example files.
   - All output must be in English.

