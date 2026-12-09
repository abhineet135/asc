# Public pages of the service-centre app

Static pages only (no data, no secrets): the customer's live tracking page (`t/`), the privacy policy and the
"delete my account and data" page. Change the app's name and support email in `config.js`.

`app/` is the web version for office staff (built from the app's screens by `build_site.py`; the code is scrambled and carries a copyright notice).
It holds no data and no secrets: the publishable key in `app/config.js` is meant to be public, and what each
login may read or change is decided by the database rules. Opening it on a computer: `https://<this site>/app/`.
