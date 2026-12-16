# DAVV Connect — Image-free edition

A calm, image-free refresh of the current DAVV Connect browser prototype. It keeps the sign-in and profile flow, dashboard, communities, department directory, and notices while using initials, interface icons, and CSS styling in place of photos and logo artwork.

## Open in VS Code

Choose File → Open Folder and select this folder.

## Run the site

Open index.html with Live Server, or run this from the project folder:

    python -m http.server 5500

Then open http://localhost:5500/index.html. Bootstrap is loaded from a CDN, so an internet connection is needed for its layout and modal components.

## Project files

- index.html, signup.html, onboarding.html: account flow
- home.html, communities.html, departments.html, notices.html: app pages
- app.js: page behavior and local demo data
- style.css: visual styles and responsive layouts

The prototype stores demo accounts, groups, and chats in the browser. Notices and events are sample content; this folder does not connect to a university data service.
