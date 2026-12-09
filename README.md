# De Overcomers' Schools Website

A responsive, multi-page static website prepared for GitHub Pages.

## Pages

- Home
- About Us
- Academics
- Admissions
- Gallery (photos, video previews and YouTube embeds)
- Blog & News
- Contact

## Technology

- HTML5
- Bootstrap 5.3.3 (CDN)
- CSS3
- Vanilla JavaScript
- Bootstrap Carousel (10-second autoplay)
- Schema.org School structured data
- SEO metadata, sitemap.xml, robots.txt and custom 404 page

This project deliberately uses a static multi-page architecture rather than Angular. Angular requires a build pipeline and adds complexity for a content-led school website; Bootstrap and small JavaScript enhancements provide the requested responsive and interactive features while keeping GitHub Pages deployment simple (no build step).

## Preview locally

Open `index.html` in a browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on GitHub Pages

1. Create a new GitHub repository, e.g. `de-overcomers-school-website`.
2. Extract this ZIP file.
3. Upload the **contents** of this folder (make sure `index.html` is at the repository root, not inside another nested folder).
4. Commit the files to the `main` branch.
5. In GitHub, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main** and folder **/(root)**, then Save.
8. Wait for the deployment. GitHub will show the public Pages URL in Settings → Pages.

The website uses relative internal links and can be published as a project site. When using a `username.github.io/repository-name/` URL, update the canonical URLs and sitemap to the final custom domain or Pages URL before launch.

## Before public launch

- Confirm the correct official school phone number, email, address and social profile links.
- Confirm the final domain and update canonical URLs, sitemap and structured data.
- Replace sample blog copy with approved school news and real updates.
- Review the admissions form and contact details.
- Obtain appropriate consent before publishing identifiable pupil photos/videos.
- See `VIDEO-GUIDE.md` for adding and publishing videos.

## Forms and video upload notes

Admissions and contact forms open WhatsApp with the visitor's form details pre-filled. They do not silently send data to a server.

The Gallery page includes a browser-local video preview picker and YouTube preview embedder. A static GitHub Pages website cannot store files uploaded by visitors. To publish an MP4, add it to `assets/videos/` and commit it to the repository, or host it on a video platform and embed it. Instructions and a code sample are in `VIDEO-GUIDE.md`.
