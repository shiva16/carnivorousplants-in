# carnivorousplants.in — Media Uploads

Drop product images into the `images/` folder via the GitHub browser interface, then run the pull script on the server to import them into WordPress.

## How to upload an image

1. Open this repo in your browser: https://github.com/shiva16/carnivorousplants-in
2. Click into the `images/` folder
3. Click **Add file → Upload files**
4. Drag and drop your image(s) → **Commit changes**

## How to pull to the server

SSH into the server and run:

```bash
bash /opt/phyto-media-pull/carnivorousplants-in.sh
```

This will download new images from this repo and add them to the WordPress media library at **carnivorousplants.in**.

## Notes
- Supported formats: JPG, PNG, WEBP, GIF
- File names become the image title in WordPress — name them clearly
- Images already imported are skipped (no duplicates)
