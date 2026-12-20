# Kleano Housekeeping and Security Services: Website

A responsive single-page business website built with semantic HTML5, CSS3 and vanilla JavaScript. No frameworks, no build step, no external requests (system fonts only).

## Files
- `index.html`: page structure and content
- `style.css`: layout, indigo and deep-yellow theme, responsive rules. The logo is embedded inside this file, so no separate image file is needed
- `script.js`: mobile menu, active nav highlighting, service tabs, client filter and search, copy buttons, form validation, back-to-top

## Run locally
Open `index.html` in a browser, or from this folder run `python3 -m http.server 8000` and visit http://localhost:8000.

## Deploy on GitHub Pages
1. Create a new GitHub repository (for example `kleano-website`).
2. Upload all four files to the repository root (drag and drop them on the repository page, then **Commit changes**).
3. Go to **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Content notes
- All content comes from the supplied company profile.
- The inquiry form has no server. On submit it validates, shows a confirmation and opens the visitor's email app with a message pre-filled to kleano.sisodia@gmail.com. It needs a mail app set up on the visitor's device.
- Omitted on purpose: PAN, tax registration number, annual turnover, fax number, website URL.
- The 9:00 AM to 7:00 PM hours appear only on the security services desk.
- The client list is plain text and labeled a partial list.

## Updating content
- Clients: edit the `<li data-sector="...">` items in `index.html`. Sectors are `gov`, `hosp`, `retail`, `health`, `edu`.
- Phone and email: update the links in the Contact section and footer of `index.html`, and the `EMAIL` constant at the top of `script.js`.
- Colors: change the variables at the top of `style.css` (`--navy`, `--navy2`, `--accent`).
