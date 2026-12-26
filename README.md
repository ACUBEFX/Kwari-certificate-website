# Kwari E-Market Certificate Verification Website

## Included
- `index.html` — certificate verification page
- `assets/certificate-template.png` — the supplied certificate artwork

## Verified names
The starter list currently contains:
- Sani Fiddala
- Maryam Ismail
- Ahmad Abubakar

To add more names, edit `VERIFIED_VOLUNTEERS` in `index.html`. Keep each name in quotation marks and separate entries with commas.

## Deploy to Vercel
1. Extract this ZIP.
2. Create a new GitHub repository and upload `index.html` and the `assets` folder (keep the folder structure).
3. In Vercel, choose **Add New → Project**, import that GitHub repository, and deploy.
4. No build command or environment variables are required for this static website.

## Certificate PDF
The website uses the supplied image as the certificate background and overlays the verified volunteer's name and certificate number. The Download button opens the browser print dialog. Choose **Save as PDF**, paper size **A4**, orientation **Landscape**, and enable **Background graphics**.

## Important
This is a simple hardcoded-name verification system. The names are included in the public website's JavaScript and can be viewed by technically capable visitors. It is suitable for a basic event certificate portal, not confidential attendance records. Anyone who knows a verified name may request that person's certificate. For stronger verification, add a unique private code or another check.
