# Sivaram Cheruvu

Static copy of the academic site at [sivaramcheruvu.com](https://sivaramcheruvu.com), laid out so GitHub Pages can serve it. The pages are plain HTML. There is no build step.

## Edit the site

Change the words in the page file, then commit. You do not need to touch the stylesheet for ordinary updates.

| Page | File |
| --- | --- |
| Home | `index.html` |
| Publications | `research/index.html` |
| Working Papers | `research-1/index.html` |
| Teaching | `teaching/index.html` |

The same navigation is copied at the top of each of those files, and in `404.html`. If you add or rename a page, update that block in every file.

PDFs, syllabi, and the replication zip live in `s/` and keep the addresses they had on the old site, such as `/s/Cheruvu_CV.pdf`. To replace the CV, upload a new file with the same name. The portrait is `assets/images/sivaram-cheruvu.jpg`.

Publication and working-paper abstracts are `<details>` blocks. The first abstract on each page starts open. Delete the word `open` to leave one collapsed, or add `open` to start it expanded.

Colors, type, and spacing are in `assets/css/style.css`. The live Squarespace site used Adobe fonts (Minerva Modern and Minion Pro Display). This copy uses the free fonts Outfit and Libre Baskerville, which are stored in `assets/fonts/`.

## Turn on GitHub Pages

1. On GitHub, open this repository and go to **Settings**, then **Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Branch: **main**. Folder: **/ (root)**. Save.

GitHub will publish the files in the repository as they are. The site does not use Jekyll (see `.nojekyll`). When the deployment finishes, the site is at `https://scheruvu1.github.io`.

GitHub publishes a **private** user site only on GitHub Pro. A **public** repository publishes on the free plan. Nothing in the site itself depends on a paid feature.

## Point sivaramcheruvu.com here later

Do this after you have looked at the GitHub Pages site and are ready to leave Squarespace. This repository does not contain a `CNAME` file, so it will not take over the domain on its own.

1. In the repository, go to **Settings**, then **Pages**, and enter `sivaramcheruvu.com` under **Custom domain**. Save. GitHub adds a `CNAME` file when you do this.
2. At the DNS host for the domain, remove the Squarespace records when you are ready to switch, and point the apex domain at GitHub Pages with all four A records:

   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`

   For IPv6, add these AAAA records as well:

   - `2606:50c0:8000::153`
   - `2606:50c0:8001::153`
   - `2606:50c0:8002::153`
   - `2606:50c0:8003::153`

3. Add a CNAME record for `www` pointing at `scheruvu1.github.io`. GitHub will redirect `www` and the apex to each other once both are set.
4. Back in Pages, wait until the DNS check passes, then turn on **Enforce HTTPS**. The certificate can take a while to appear after the DNS change.

Leave the Squarespace site up until the domain loads this copy over HTTPS.
