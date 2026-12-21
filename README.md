# Royal Office

Royal Office is a free office suite that runs in the browser: documents, spreadsheets, presentations and PDF tools.
- It opens and saves Word, Excel, PowerPoint and PDF files.
- It works offline after the first visit.
- Customers with a Royalman Cloud account can save files to their account, share view links and edit together.

This project was moved out of the Royalman Cloud repo on 21 Dec 2026. The source was royalman-cloud at commit `04fca53`.

## What's here

| Folder | What it is |
|---|---|
| `web/` | The app. Plain HTML, CSS and JavaScript with no build step. `index.html` is the entry point and `office-sw.js` is the offline service worker. `lib/` holds third-party libraries (ExcelJS, JSZip, mammoth, pdf.js, pdf-lib, PptxGenJS, DOMPurify). |
| `android/` | The Android app: a WebView wrapper around `web/`, which is bundled offline. Build it with `android/build.sh <output.apk>` (Ubuntu needs aapt, apksigner, zipalign, dalvik-exchange, android-sdk-platform-23 and a JDK). The test signing key stays in `~/.royal-office-test.jks` and is never committed. |
| `api/` | The server side, kept as a reference copy. It's a Fastify plugin with routes for saved files, sharing and editing together, plus its Postgres migrations and its test. |

## How it runs today

Hosting hasn't been decided yet, so **royalmancloud.com/office is still served by the Royalman Cloud repo**:
- the app is in `portal/web/public/office/` and `portal/web/public/office-sw.js`
- the API is in `dashboard/api/src/portal/office.js`
- the database tables come from migrations 083 and 084

The app relies on the Royalman Cloud customer API for:
- sign-in, using the Royalman account cookie
- `/api/account/office/*` for saved files and sharing
- `/api/account/office-together/*` for editing together
- `/api/public/office/:token` for shared view links

The website no longer links to Royal Office anywhere (menus, footer, product list and sitemap), and search engines are told to skip `/office`.

## Until hosting moves

Make changes here, then copy them to the same files in the Royalman Cloud repo so both stay the same.

Once a host is chosen (for example office.royalmancloud.com):
1. Deploy `web/` there.
2. Point its `/api/...` calls at the customer API, or move `api/` into its own service.
3. Remove the copy from the Royalman Cloud repo.
4. Redirect royalmancloud.com/office to the new address.

Customers' saved files live in the Royalman Cloud database (`office_files`), so they stay safe throughout.
