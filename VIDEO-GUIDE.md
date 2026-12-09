# Video gallery publishing guide

The website is static so it can be hosted directly on GitHub Pages.

## Option 1 — Publish a video file with the website

1. Copy a compressed MP4 (H.264 recommended) into `assets/videos/`, for example `school-open-day.mp4`.
2. Add a video card inside the `School video library` section of `gallery/index.html`:

```html
<div class="col-md-6">
  <div class="content-card">
    <div class="video-frame">
      <video controls preload="metadata" poster="../assets/images/campus-building.jpg">
        <source src="../assets/videos/school-open-day.mp4" type="video/mp4">
        Your browser does not support HTML video.
      </video>
    </div>
    <h5 class="mt-3">School Open Day</h5>
    <p class="text-secondary mb-0">Highlights from our school open day.</p>
  </div>
</div>
```

3. Commit and push the new video and HTML change to GitHub. It will appear on the live site after GitHub Pages deploys.

**Important:** The file picker on the gallery page is a local preview tool only. GitHub Pages cannot receive and store uploaded files through a static HTML page. Publishing a file requires adding it to the repository and pushing the change. For large or frequent videos, upload to YouTube (preferably unlisted or public as appropriate) and embed the video, or connect a dedicated media hosting service.

## Option 2 — Embed a YouTube video

Use the Add a YouTube video preview field on the gallery page to check a YouTube link. For a permanent listing, add an iframe card using the following pattern:

```html
<div class="col-md-6">
  <div class="video-frame">
    <iframe
      src="https://www.youtube-nocookie.com/embed/YOUTUBE_VIDEO_ID"
      title="De Overcomers school video"
      loading="lazy"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </div>
  <h5 class="mt-3">Video title</h5>
</div>
```

Replace `YOUTUBE_VIDEO_ID` with the ID from the YouTube link.

## Updating photos

Put new images in `assets/images/`, then add an image card in `gallery/index.html`. Use descriptive `alt` text and optimise images before uploading.

## Privacy and consent

Before publishing identifiable photos or videos of pupils, confirm that the school has the appropriate parent/guardian consent and follow the school's media policy.
