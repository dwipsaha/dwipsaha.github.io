# Protik Saha Dwip — GitHub Pages Website

## Upload
1. Download and extract `protik-saha-dwip-website.zip`.
2. Upload ALL files and pages from this folder into the ROOT of your GitHub repository.
3. Keep `index.html` at the repository root.
4. GitHub repository → Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

## Pages
- index.html — Home
- about.html — About
- education.html — Education (English/Bangla toggle)
- blog.html — Blogger feed (up to 500 latest posts)
- blog-post.html — Full post content displayed inside this GitHub website
- projects.html — Featured projects (Shuvo Saha Portfolio & Research; Wish Maker Studio)
- contact.html — Contact
- style.css — Shared design

## Blogger direct loading
The Home and Blog pages use Blogger's public JSONP feed and display up to 500 latest posts. Blog posts must be publicly visible. Clicking a post opens `blog-post.html` on this GitHub website and loads the post body, rather than navigating away to Blogger. Some embedded third-party media may still be subject to the provider's embed restrictions.

## Edit later
- Edit each page's HTML to update its text.
- Replace the profile photo placeholder in `index.html` with:
  `<img src="YOUR_IMAGE_URL" alt="Protik Saha Dwip">`
- Replace `href="#"` in the social icons in each page's shared header with your actual social profile URLs.
- Add new sections by creating another HTML page and adding a navigation link.

## Important
Blogger feed is not guaranteed to load if the Blogger site/feed is private or blocked. If posts don't appear, set Blogger Settings → Privacy → Visible to search engines ON and make sure the blog is public.
