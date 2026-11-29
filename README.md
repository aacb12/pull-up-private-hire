# Pull Up Private Hire website

One-page site for Pull Up Private Hire (airport transfers and long-distance journeys from Glasgow), plus a privacy page. It uses the same branding, fonts and components as [Pull Up Driving School](https://pullupdrivingschool.co.uk/).

Plain HTML/CSS/JS, no build step. Open `index.html` or run `python3 -m http.server` in this folder.

Live at **https://pullupprivatehire.co.uk/**

## Hosting

GitHub Pages serves the `main` branch of this public repo, so every push to `main` updates the live site within a minute or two. `.nojekyll` tells GitHub to serve the files as they are.

The `CNAME` file gives the site its domain, and the old address (https://aacb12.github.io/pull-up-private-hire/) redirects to it. GitHub serves `404.html` at any missing URL, so it uses `<base href="/">` to find the stylesheet and images.

Browsers keep a copy of each file for up to 10 minutes. The pages load `styles.css?v=4` and `script.js?v=4`, so a returning visitor never mixes a new page with an old stylesheet. **When you change `styles.css` or `script.js`, raise the number** in `index.html`, `404.html` and `privacy/index.html`.

### Domain

pullupprivatehire.co.uk was bought in November 2026 through eweball (TROL Ltd, on the 20i platform), the same place as pullupdrivingschool.co.uk. Its DNS is managed in the eweball control panel, with these records pointing it at GitHub Pages:

| Name | Type | Value |
|---|---|---|
| `@` | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `@` | A | `185.199.110.153` |
| `@` | A | `185.199.111.153` |
| `www` | CNAME | `aacb12.github.io` |

GitHub redirects `www` to the main address and provides the HTTPS certificate (**Settings → Pages → Enforce HTTPS**). If the address ever changes, update `CNAME` and the URLs in `index.html` (canonical, og tags, structured data), `privacy/index.html`, `robots.txt` and `sitemap.xml`.

## How the quote form works

There's no backend. The quote form in the hero builds a message with the journey details (pick-up, drop-off, date, time, return, passengers, suitcases, flight number) and opens WhatsApp with it ready to send. "Or send by email instead" does the same with an email. Each row in the fixed price list fills in the drop-off and jumps to the form.

The owner's car takes up to 4 passengers and 2 large suitcases. When a job doesn't fit, he passes it to drivers he knows with bigger vehicles. So the form lets people choose up to "9 or more" passengers and "7 or more" suitcases. On purpose, the page doesn't say whose car it will be, how big his car is, or that the business has one car. (There's no "Your car" section for the same reason.) It only says the fixed prices are for up to 4 passengers.

## Prices

The Fixed prices section (`#prices` in `index.html`) comes straight after the hero and is the only place destinations and prices are listed. The owner wanted prices near the top, so the hero has a "See our fixed prices" button. The page doesn't list "airports we cover" or show cards marked "Get a price", because he'll go to any airport. The note "Fixed prices are based on a maximum of 4 passengers", which he asked for, sits above the lists.

This is his full list as of November 2026, in his order, and every price is one way. The only London airport price is Heathrow's: he asked for the other London airports not to be mentioned. To change a price, edit its row in the list.

## Logo

`images/logo-header.png` and `images/logo-stacked.png` are the driving school logos with "DRIVING SCHOOL" replaced by "PRIVATE HIRE", set in Montserrat Italic to match the original lettering. The favicon and app icon are the same PU mark as the driving school. `images/og-image.jpg` is the preview picture shown when the link is shared.

## Checking layouts

`.preview/` (not committed) has helper pages for headless Chrome while `python3 -m http.server` is running:
- `.preview/full.html?w=390&h=11000` shows the whole page at phone width and reports anything wider than the screen
- `.preview/formtest.html` fills in and submits the quote form and prints the WhatsApp message

## Wording

The site says "private hire", not "taxi". In Scotland a taxi (hackney carriage) and a private hire car have different licences, and private hire journeys must be pre-booked.

## Still to check with the owner

- **Contact details.** Phone, WhatsApp and email are the driving school's (07741 405694, puotl@outlook.com), in `index.html`, `script.js` and `privacy/index.html`. Change them if the private hire side uses different ones.
- **Licence.** The page doesn't mention the licence. Add the council licence number (the footer is a good place) if he wants it shown.
- **Promises on the page.** Confirm he's happy to offer each one: flight tracking, early and late pick-ups, help with bags, comfort stops on long trips. The FAQ answer on child seats says to ask.
- **Business name.** The privacy policy names "Pull Up Private Hire" only. Add the limited company name and number if it trades through one (e.g. Pull Up Driving Ltd).
- **Terms and conditions.** Not written yet. They need his cancellation, waiting time and payment policy.
- **Driving school site.** Its footer links to this site. Point the link at https://pullupprivatehire.co.uk/.
