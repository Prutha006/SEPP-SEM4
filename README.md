# Import-Export Management System (front-end demo)

A semester project website for a fictional company, IEMCO
(Import and Export Management and Co.).
It uses only HTML, CSS and JavaScript. There is no database: sample data is in
`js/data.js`, and changes are saved in the browser with localStorage.

## How to run

1. Unzip the folder.
2. Open `index.html` in **Chrome or Edge**.

If you use VS Code, right-click `index.html` and choose "Open with Live Server".
Use Live Server for **Firefox**, because it may not share saved data between
pages that are opened straight from a folder.

The fonts come from Google Fonts. Without internet, Georgia and Segoe UI are used.

## Demo logins

| User | Username | Password |
|---|---|---|
| Admin | admin | Admin@123 |
| Import Manager | import | Import@123 |
| Export Manager | export | Export@123 |
| Finance Manager | finance | Finance@123 |
| Customer Service | service | Service@123 |
| Customer | customer | Customer@123 |
| Account Manager | account | Account@123 |

They are also shown on the login page. To hide them, delete the `demo-login`
box in `login.html`. This login is only a demo and is not secure.

## A demo to show in class

1. Home page > Register as a customer > accept the terms > fill in the form.
2. Note the request number on the status page.
3. Log in as Admin > Registration requests > Review > Approve.
4. Open "Check request status" again. The login details are now there.
5. As Admin, open Order management and approve `EXP-2026-0191`.
6. Log in as the Export Manager. The order is now in that dashboard.
7. As Admin, open Complaints, approve `CMP-0062` and send it to Finance.
8. Log in as the Finance Manager. The refund is in the list.

Before presenting, use Admin > Settings > **Reset demo data**.

## Folders and files

```
index.html                  Home
about.html                  Company, history, departments
our-work.html               Examples of orders
services.html               Services and products
import-export.html          Steps and papers for import and export
countries.html              Countries and ports
certifications.html         List of certificates
certificate.html            One certificate (certificate.html?id=iso)
contact.html                Contact form
about-website.html          About this website and disclaimer
terms.html                  Registration step 1: terms
customer-register.html      Registration step 2: form
registration-status.html    Registration step 3: status
login.html                  Customer, employee and admin login
forgot-password.html        Forgot password (simulated)
admin-*.html                The 10 Admin pages
import-dashboard.html, export-dashboard.html
                            Integrated Import and Export module dashboards
finance-, service-, customer-dashboard.html
                            Starter pages for the other modules

css/style.css               THEME: colours, fonts, buttons, tables, header, footer
css/public.css              Public pages
css/forms.css               Fields, login, registration
css/admin.css               Sidebar, top bar, charts (all dashboards)

js/company.js               COMPANY NAME, tagline, phone and email
js/data.js                  Sample data, getData() and saveData()
js/main.js                  Messages, pop-up windows, form checks, dates, rupees
js/layout.js                Header, footer, sidebar, menus, login check
js/public.js                Certificates and contact form
js/auth.js                  Login
js/register.js              Registration
js/admin.js                 Sorting, filters, charts
js/admin-<page>.js          One file for each Admin page
js/role-dashboard.js        Starter pages for the other modules
```

## For teammates: adding your pages

1. Copy a starter page, for example `export-dashboard.html`.
2. Keep these CSS files: `style.css`, `forms.css`, `admin.css`.
   Put your own styles in a new file, for example `css/export.css`.
3. In `<body>`, set `data-role` (import, export, finance, service or customer)
   and `data-page` (a short name for the page).
4. Add the page to your role in `DASHBOARD_MENUS` in `js/layout.js`.
5. Load the scripts in this order: company, data, main, layout, admin, then your own file.
   The order matters because later files use functions of earlier files.
6. Use the variables, such as `var(--primary-color)`, never a new colour code.

Useful ready-made parts:

| You need | Use |
|---|---|
| Button | `<a class="btn">`, `btn btn-outline`, `btn btn-approve`, `btn btn-reject` |
| White box | `<div class="card">` |
| Table | `<div class="table-wrap"><table class="data-table">` |
| Status label | `badge("Pending")` in JavaScript |
| Message | `showToast("Saved.")` |
| Pop-up window | `openModal(title, html, buttons)` |
| Company name in HTML | `<span data-company="name">IEMCO</span>` |
| Company name in JavaScript | `COMPANY.name` |
| One record by its number | `findById(getData("orders"), "EXP-2026-0191")` |
| Read or save data | `getData("orders")`, `saveData("orders", orders)` |
| Tell the Admin something | `addNotification(type, title, text, from, link)` |

## Navigation

- **Menu bar:** `PUBLIC_MENU` in `js/layout.js`. It stays at the top of every public page.
  The home page has the logo and login buttons above it. Other pages have the logo inside it.
- **Dashboards:** the sidebar list is `DASHBOARD_MENUS`. "Website home" in the top bar
  opens the public website, and "Open my dashboard" there brings you back.

## Understanding the code

- **One theme.** Colours are variables at the top of `css/style.css`. Change
  `--primary-color` there and every page changes.
- **One header and sidebar.** `js/layout.js` puts them into empty boxes such as
  `<header id="site-header"></header>`, so a menu is edited in one place.
- **Data, then drawing.** Admin pages follow the same pattern: read a list with
  `getData()`, build table rows in `drawTable()`, and after a change call
  `saveData()` and draw again. Read `js/admin-registrations.js` first.
- **Short functions.** `(item) => item.status === "Pending"` means: take `item` and give
  back true if its status is Pending. It is the short way to write a small function.
- **`safe()`** must be used for text that a user typed, before it goes into HTML.
  It stops typed code from running on the page.

## What to change first

- Company name, tagline, phone and email: `js/company.js`. Change the text there,
  save, refresh, and every page shows it. The sample emails of employees are in
  `js/data.js`.
- Sample data: `js/data.js`. Then use Reset demo data to see it.
- Certificates: the list at the top of `js/public.js`.
- Home page photo: `assets/images/hero-ship.jpg`. The current file has pngtree
  watermarks, so replace it with a licensed photo and keep the same file name.

## Limits of the demo

- PDF links show a short message, because there are no PDF files.
- No emails, payments or live tracking.
- The dashboard chart and finance figures show the year 2026.
- Data is saved in one browser only. Another computer starts with the sample data.


## Import and Export modules

The Import and Export dashboards now use the same SEPP login, sidebar, top bar,
theme and shared order data as the rest of the website. Their sidebar links jump
to the relevant sections of each dashboard. Orders in the shared `orders` data
are displayed in the corresponding module.

The operational update forms are prototype-only and save entries in the current
browser's local storage. They do not use a server or shared database.
