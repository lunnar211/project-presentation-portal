# Project + Presentation Portal — Class 5 to 9
Project 10 marks (handwritten A4, submit in school) + Presentation 10 marks (Gamma).
Student entry: class/section/name (roll+topic auto), Gamma link. Teacher: A4 submitted tick, marks /10+/10, CSV export. Data in browser localStorage.
Admin: only karkimadan48@gmail.com. First time in portal Admin Panel: type email, create password + confirm, Set Password & Login (hash saved in that browser). Admin sees all classes/sections, filter by class/status/search, name/roll/phone/address/topic/Gamma/A4/presented/marks/status, CSV export. Student entry now also phone + address.

Class codes (22 Dec 2026): each section has its own code, printed only in that class PDF (teacher distributes PDF; PDFs are NOT in this public repo/portal anymore, otherwise public could read codes). Portal student entry stays locked until correct section code is typed (hashes only in code, no plaintext). Admin login bypasses class codes. Honest limit: static site, data in browser localStorage; code stops normal public/other-class access, technical person can inspect page source — backend needed for 100% security.

Central database (22 Dec 2026): student submit POSTs to DriveVerse server /portal/submit (Neon/Postgres state), class code validated server-side. Admin login/password/marks are server-side; first admin password set needs one-time setup code given privately to owner. Admin entries load from /portal/admin/entries; marks/A4/presented/phone/address updates save via /portal/admin/update. localStorage only keeps a copy of own entry.
