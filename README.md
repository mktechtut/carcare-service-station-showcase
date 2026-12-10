# Car Care Service Station: Billing Desktop App

Windows billing software built for a car service station in Ahmedabad and used in daily operation. This repo is a showcase. The source code is private client work.

**Tech:** C# · .NET Framework 4.7.2 · WinForms · SQLite (System.Data.SQLite) · PdfSharp · QRCoder

---

## What it does

### Invoices
- Create, edit, delete, print and export invoices as PDF
- Product names autocomplete from any part of the name, and the last rate used for each product fills in automatically
- New products typed on an invoice are saved to the product catalogue
- The total is written out in Indian English words (lakhs and crores)
- Invoice numbers increase automatically and can be edited
- Each invoice carries a UPI QR code for that invoice amount, so customers can scan and pay
- Data entry works from the keyboard: Tab, Enter and the arrow keys move through the grid

### Estimates
- Uses the same screen and grid as invoices, with its own `EST-0001` numbering that resets every financial year
- Prints as an ESTIMATE with no payment details, because a quote isn't a request for payment
- **Convert to Invoice** copies everything into a new invoice for review, and each document records which one it came from or became

### Job cards
- One screen works two ways: type the whole card, or print a blank one to fill in by hand at the workshop
- Shares the customer database: a name or registration number pulls up the vehicle's earlier details
- Prints on one A4 page in capitals, with blank lines left for anything not typed

### Sharing and PDFs
- Exports multi-page A4 PDFs built with PdfSharp, using the same layout as printing
- A **WhatsApp** button sends the invoice PDF to WhatsApp Desktop through the Windows Share panel
- Shared PDFs are kept in a per-user cache that clears itself, with a separate folder for each share so files with similar names don't overwrite each other

### Data safety
- One SQLite database file. New tables are added to existing databases automatically when the app is updated
- Backup and restore. A restore can either **merge**, adding only records that are missing and overwriting nothing, or **replace** everything. A safety copy is written before either one
- The History screen shows invoices, estimates or both, in date order within each financial year

---

## Architecture

```
Forms/      WinForms screens: invoice, estimate, job card, history, print preview
Services/   Business logic: invoices, estimates, job cards, printing, PDF export, sharing
Data/       SQLite access, automatic schema updates, backup merge
Models/     Invoice, Estimate, JobCard, LineItem, Product, Customer
Helpers/    Number to words, fiscal year, UPI QR, page setup
```

Invoices and estimates use one shared line-item grid and one document renderer. Printing, print preview and PDF export all draw from the same page plan, so what's on screen matches what's printed.

---

*Built by [Mihir Kanani](https://github.com/mktechtut). Available for freelance work.*
