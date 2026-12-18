# Devinder Kaushik — Static Portfolio

## Deploy to Vercel
1. Upload the contents of this folder to a GitHub repository.
2. Import the repository into Vercel.
3. Framework Preset: Other.
4. Build Command: leave empty.
5. Output Directory: `.`.
6. Deploy.

No PHP, MySQL, Docker, TiDB or server runtime is required.

## Edit content
Edit `assets/content.js`.
- Change name, email and text.
- Add more objects to `research` for additional research projects.
- Add more objects to `blogs` for articles.
- Add more objects to `media` for gallery images.
- Put photos in `assets/` and update image paths.
Replace `assets/profile-placeholder.svg` usage with an approved client portrait.

## Limitations
This is a static site, so it has no Admin Panel or database. Content is edited in source files and redeployed. The contact form opens the visitor's email app using `mailto:` and does not save submissions. Connect a form service if you need stored enquiries.
