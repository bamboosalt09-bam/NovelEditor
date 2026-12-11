# NovelEditor

A browser-based character relationship editor. No story data or credentials are bundled. Data is fetched from the authorized private GitHub repository after authentication. By default the access token stays in page memory. Optional device persistence encrypts it using a non-extractable browser CryptoKey in IndexedDB.

## Publish
Settings → Pages → Deploy from a branch → main → / (root) → Save.

## Connect
Use a fine-grained GitHub personal access token restricted to the private data repository, with Contents read/write. Enter the token in the editor only; never commit or share it. Changes are saved to the private JSON file automatically. If concurrent changes conflict, export a local JSON backup before reloading.

## v0.4 device sign-in
Opt in to device sign-in before connecting, or while connected. Reopening the editor attempts automatic authentication. Disconnect clears the saved token; the separate forget button removes persistent authentication without ending the current connection. Browser storage can be cleared or evicted. Encryption does not protect against malicious scripts on the same origin; use only a trusted device and a repository-scoped, expiring token. No credential is committed to GitHub.
