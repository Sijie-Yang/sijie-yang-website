# Original images

Full-resolution originals of images that the website serves in a smaller size.
The folder mirrors the site paths, e.g. `_originals/assets/img/gallery/261005_1.jpg`
is the original of `assets/img/gallery/261005_1.jpg`.

This folder is not built or published (Jekyll skips folders that start with `_`),
so it only lives here in the repository as a backup.

Web copies were made with ImageMagick:

- Gallery photos: `convert IN -auto-orient -resize '2000x2000>' -strip -quality 82 -interlace JPEG OUT`
- Homepage featured images (`assets/img/about/`): resized to max 1400 px; PNG kept where the image has transparency, otherwise JPG (quality 85).

When adding new gallery photos, put the camera original here and the resized copy in `assets/img/gallery/`.
