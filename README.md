# Srilatha — Personal Portfolio

A responsive, single-page portfolio built with semantic HTML, CSS, and vanilla JavaScript. No build step or paid service is required.

## Project files

- `index.html` — portfolio content and accessible page structure
- `style.css` — responsive layout, visual design, and reduced-motion support
- `script.js` — mobile navigation, active section state, reveal effects, contact mailto form
- `favicon.svg` — simple portfolio favicon
- `images/profile.webp` — add Srilatha's real profile photo here
- `assets/resume.pdf` — add Srilatha's real resume here

The profile image and resume were not present in the project folder when this site was created. No substitute image or resume has been generated. The page uses the requested file paths and shows a designed initials fallback if the photo is missing. Add the real files at the paths above to enable the photo and resume links.

## Run in VS Code

1. Open this folder in VS Code.
2. Add the real profile image to `images/profile.webp` and resume PDF to `assets/resume.pdf`.
3. Open `index.html` in a browser. For a local web-server preview, install the free **Live Server** extension, right-click `index.html`, and choose **Open with Live Server**.

## Preview in Google Chrome

With Live Server running, use its **Open in Browser** action and select Google Chrome, or copy the local URL shown by Live Server (usually `http://127.0.0.1:5500`) into Chrome. Without an extension, you can open `index.html` directly in Chrome; the external Google Fonts request needs an internet connection.

## Update your photo or resume

- Replace `images/profile.webp` with your own photo, keeping that exact filename and path. The image is displayed with `object-fit: cover`; adjust `object-position` in `style.css` if you want to reposition the crop.
- Replace `assets/resume.pdf` with your latest PDF, keeping that exact filename and path. The hero and resume-section buttons link to this file.

## Publish for free with GitHub Pages

1. Create a GitHub repository and upload the contents of this folder, including the `images` and `assets` files.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your default branch and the repository root (`/`), then save.
4. Wait for the Pages deployment and open the URL GitHub provides. Your site is static; the contact form prepares a message in the visitor's email app and does not send data to a backend.

## Completion checklist

- [ ] Add the actual profile photo at `images/profile.webp`.
- [ ] Add the actual resume PDF at `assets/resume.pdf`.
- [ ] Preview in Chrome at desktop and mobile widths; check the menu, section links, resume links, social links, and contact form.
- [ ] Confirm the browser can open the installed email app when the contact form is submitted.
- [ ] After publishing, check the deployed page and all asset links on GitHub Pages.

The LinkedIn and GitHub links point to the supplied profiles. Project repositories, demos, and certificate verification links were not supplied, so none have been fabricated.
