# Privacy policy — ePIS Investigation Assistant by Dr Deo Raj Suberi MM711

Last updated: 29 December 2026

## In one sentence

The extension reads the ePIS pages and reports you open, works out its summary **inside your browser**, and **sends no patient data to the author or to any service**. There is no server, no account, no analytics, no advertising and no tracking.

## What it reads

On ePIS (`epis.gov.bt` and its sub-domains), for the patient you open, the extension reads:
- lab and radiology reports you open;
- result tables and cumulative laboratory results;
- previous visits, discharge summaries, vital signs and development forms;
- notes, nursing charts and patient banner details (age, sex, visit date, department, ward, room, bed).

Some of this is read automatically when a patient is opened (clinical notes and cumulative results). The rest is read when you ask for it.

**NICU flowsheet (optional).** If you paste the link of your unit's Google Sheet, the extension asks for access to `docs.google.com` and reads that sheet, without your Google account or cookies. It reads no other website.

## What it does with it

- The data is processed in your browser's memory to show tables, interpretations and copy-ready notes.
- The extension only downloads: it asks ePIS (and, if set up, your NICU Google Sheet) for pages. It uploads no patient data. Its content-security policy allows connections only to ePIS and `docs.google.com`.
- Nothing is written into ePIS. The extension never saves, submits or changes anything there.
- The AI tab prepares a text that you can copy. The extension does not send it anywhere. It tries to remove names and phone numbers, but can miss some: **check the text before you paste it into any outside service**, because it leaves your computer when you do.

## What it stores

- **Session storage**, cleared when the browser closes: which browser tab belongs to which patient visit (tab numbers and visit numbers only).
- **Local storage (stays on this computer):**
  - your settings (automatic patient tabs, colour theme) and formats you save yourself (templates only);
  - the links to your NICU Google Sheets, if you add them;
  - **NICU daily record:** for NICU babies, the flowsheet values of each day that was read, so that a day-by-day trend can be shown. It holds no name or ePIS number (the record is filed under a one-way code). A record not updated for 60 days is deleted the next time the NICU record is saved, and you can delete a baby's record at any time.
- Apart from the NICU daily record, patient data is not saved. Closing the tab or pressing "Start next patient" erases what was read.

## Sharing

None. No data is sold, shared or transferred to anyone, including the author.

## Permissions and why

| Permission | Why |
|---|---|
| Access to `epis.gov.bt` | To read the ePIS page or report you are viewing |
| Access to `docs.google.com` (optional, asked only if you add a sheet link) | To read the NICU flowsheet |
| `scripting` | To read the open ePIS page when you press "Read this page" |
| `sidePanel` | To show the assistant beside ePIS |
| `storage` | For the items listed under "What it stores" |

## Clinical use

The interpretations are drafts produced by fixed rules. They are not a diagnosis, and the extension is not a medical device. Always check against the original reports.

## Contact

Dr Deo Raj Suberi (MM711). Questions about this policy: see the contact on the store listing page.
