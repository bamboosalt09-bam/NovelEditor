# NovelEditor

A browser-based character relationship editor. No story data or credentials are bundled. Data is fetched from the authorized private GitHub repository after authentication. The access token stays in page memory only.

## Publish
Settings → Pages → Deploy from a branch → main → / (root) → Save.

## Connect
Use a fine-grained GitHub personal access token restricted to the private data repository, with Contents read/write. Enter the token in the editor only; never commit or share it. Changes are saved to the private JSON file automatically. If concurrent changes conflict, export a local JSON backup before reloading.
