# STRADA Passo Sera — GitHub Pages Deployment Package

Complete static website: gaming portal + full STRADA game (92 MB assets) +
AdSense verification + root-level ads.txt. No build step needed.

## Recommended repository (best for AdSense)
Create a PUBLIC repository named exactly:

    mehuldocs3-netizen.github.io

Then the site URL is https://mehuldocs3-netizen.github.io/ and ads.txt sits
at the domain root: https://mehuldocs3-netizen.github.io/ads.txt

## Deploy steps (Git on your computer)
1. Create the public repo above on github.com (no README/.gitignore).
2. Unzip this package, open a terminal in the unzipped folder, run:
       git init
       git add .
       git commit -m "STRADA Passo Sera portal"
       git branch -M main
       git remote add origin https://github.com/mehuldocs3-netizen/mehuldocs3-netizen.github.io.git
       git push -u origin main
3. On GitHub: repo Settings -> Pages -> Source: Deploy from a branch ->
   Branch: main, folder: / (root) -> Save.
4. Wait a few minutes, open https://mehuldocs3-netizen.github.io/
   Test: Home, Play (game loads), News, Reviews, Guides, Privacy, ads.txt.

## Alternative: upload in browser
Repo -> Add file -> Upload files -> drag the unzipped folder contents.
Every file is under GitHub's 25 MB web-upload limit, but there are ~95 files
in subfolders; Git push above is more reliable.

## AdSense (existing account, do not create a new one)
Publisher ID already configured: pub-3026625846564867
- Verification meta tag is in every page head.
- AdSense script + labelled ad slots are on content pages only, never on Play.
- ads.txt at site root contains the exact Google line.
Steps: adsense.google.com (sign in as mehuldesiupay@gmail.com) -> Sites -> Add site ->
mehuldocs3-netizen.github.io -> verify with the meta tag method -> Request
review. Approval is Google's decision and can take days to weeks.
After approval, create ad units (Ads -> By ad unit) and replace the
"Ad space" placeholders, or enable Auto ads (script already on content pages).

## Notes
- Game: independent copy of Leonxlnx/Strada (MIT), commit 49c6e86.
  LICENSE, THREE-LICENSE.txt, QR-LICENSE.txt preserved at root and in play/.
- Solo Drive, Time Trial, AI Race work. Private-drive multiplayer needs a
  server and is not in this static copy.
- If you use a different repo name/domain, update sitemap.xml and robots.txt
  URLs to match.
