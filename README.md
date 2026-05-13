# nplive — NP Create auto-update channel

Signed patch manifests for the NP Create / vcam-pc dashboard.

Customers' `UpdatePoller` hits `updates/manifest.json` every 6 h and
applies the patch ZIP listed in the (Ed25519-signed) payload.

Do not edit `updates/` by hand — files here are produced by
`vcam-pc/tools/publish_update.py` and verified end-to-end against
`.private_key`.
