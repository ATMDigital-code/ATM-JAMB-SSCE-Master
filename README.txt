ATM JAMB & SSCE MASTER V2
==========================

Developer: Abdussalam Tahir Malumfashi
Organisation: ATM Digital Solutions & Services
Location: Malumfashi, Katsina State, Nigeria
Email: atmdigitalservice@gmail.com
Phone/WhatsApp: 08133515448
Slogan: Learn • Collaborate • Achieve.

V2 changes
----------
- Retains the original phone-first CBT, progress, bookmarks, notes, PWA and offline app shell.
- Retains the original question bank and adds 128 original practice questions: 8 new questions for each of the 16 subjects. The packaged bank contains 256 questions in total (16 per subject).
- Migrates existing browser progress from the previous atm-master-v1 local-storage key to V2, so saved progress is retained on the same device/browser.
- Updates Premium offer to ₦1,500/month and adds a launch-list contact flow.
- Adds school, tutor and sponsorship partnership enquiries.
- Expands the archive subject selector to all available subjects.
- Uses a new local-storage key and service-worker cache name for V2.

IMPORTANT CONTENT NOTICE
------------------------
All newly added questions are original ATM practice questions. They are not represented as official JAMB, WAEC, NECO or NABTEB past questions. Historical papers must be sourced, checked and used with appropriate permission before publication.

PAYMENTS
--------
Paystack is the planned provider, but live checkout is NOT enabled in this static GitHub Pages build. Do not add a Paystack secret key to index.html or any frontend file. A secure backend must initialize transactions, verify the amount and status server-side, process signed webhooks, store entitlement state and provide authenticated premium access. The current Premium page is a launch-list/enquiry page only.

DEPLOY
------
Upload the contents of this folder to the root of your GitHub Pages repository. Keep index.html, manifest.webmanifest, sw.js and icon.svg together. After deployment, refresh the site; if an old version remains, close the installed PWA and clear its site cache before reopening.

See PAYSTACK-INTEGRATION-NOTES.txt for the secure Paystack go-live checklist.
