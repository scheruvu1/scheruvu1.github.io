# Sivaram Cheruvu

Academic site for Sivaram Cheruvu, laid out so GitHub Pages can serve it. The pages are plain HTML. There is no build step.

The earlier root site, with Outfit and Libre Baskerville and plain-text publication links, is the git tag `original-site`.

## Edit the site

Change the words in the page file, then commit. You do not need to touch the stylesheet for ordinary updates.

| Page | File |
| --- | --- |
| Home | `index.html` |
| Publications | `research/index.html` |
| Working Papers | `research-1/index.html` |
| Teaching | `teaching/index.html` |

The same navigation is copied at the top of each of those files, and in `404.html`. If you add or rename a page, update that block in every file.

PDFs, syllabi, and the replication zip live in `s/`. The CV link is `/s/Cheruvu_CV.pdf`. It is rebuilt from `Current_CV.tex` in the private repository `scheruvu1/Academic-CV`: pushing that file from Overleaf compiles it and replaces the PDF. The other `.tex` files in that repository are not published. The portrait is `assets/images/sivaram-cheruvu.jpg`.

Each publication and working paper has copper buttons, in this order: Abstract (opens the text inline), then one of PDF or Article, then Replication when that archive exists. Each course has Description, then Syllabus, when those exist. A thin line separates the entries. The first publication abstract starts open; the others, and every course description, start collapsed.

Colors, type, and spacing are in `assets/css/style.css`. The site uses Crimson Pro, stored in `assets/fonts/`. Semibold is used for the name and headings, regular for body text, and medium for the menu and buttons.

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
