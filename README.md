# Sugar ERP releases

Installers and the signed update feed for the Sugar ERP Windows desktop edition.

- The app checks `latest.json` in the newest release once a day and offers the update to the Owner.
- Every release is signed. The app installs nothing whose signature it cannot verify, whoever hosts the file.
- Installing a newer version keeps the books (the `data` folder). An older version is never installed over a newer one.

The software needs a licence key to record entries. Source code is not published here.
