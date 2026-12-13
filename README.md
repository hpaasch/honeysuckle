# carolyncallisonmurray.com

Static author site for *Honeysuckle Girl* by Carolyn Callison Murray. A single `index.html` plus `images/`. There's no build step.

## Publish on GitHub Pages
1. Create a repo and push these files to `main`.
2. Go to Settings → Pages → "Deploy from a branch" → `main` / root.
3. The `CNAME` file sets the custom domain. Once the certificate is issued, tick **Enforce HTTPS**.
4. Go to account Settings → Pages → Verified domains and verify `carolyncallisonmurray.com`.

## Namecheap DNS (carolyncallisonmurray.com)
| Type  | Host | Value |
|-------|------|-------|
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |
| CNAME | www  | <your-github-username>.github.io. |

## honeysucklegirl.com
In Namecheap, add a **URL Redirect Record** with host `@`, pointing permanently (301) to `https://carolyncallisonmurray.com`. Add the same for `www`.

## Images
Photos were resized for the web and had their metadata stripped (no GPS). If you add new photos, strip them too: `exiftool -all= file.jpg`.
