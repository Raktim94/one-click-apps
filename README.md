# OrderRestro one-click app for CapRover

A CapRover one-click app repository containing [OrderRestro](https://github.com/Raktim94/nodedr-restaurant-pos): restaurant POS, kitchen display, QR table ordering, reservations and inventory.

Add it in CapRover: **Apps > One-Click Apps/Databases > Third party repositories**, and enter

```
https://raktim94.github.io/one-click-apps
```

Then pick **OrderRestro**. It deploys the web app, the backend and PostgreSQL. It needs version 1.48.1 or newer, because the web image reads `BACKEND_URL` at runtime from that release on.

This is a stripped copy of [caprover/one-click-apps](https://github.com/caprover/one-click-apps) holding only this app. The official repository takes apps with 1k+ stars or 10k+ downloads.

Not yet tested on a live CapRover instance; the template passes the repository's own validator.
