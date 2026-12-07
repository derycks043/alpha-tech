# Alpha Tech

Alpha Tech is a responsive web design and front-end development website based in Kakamega, Kenya.

## Pages

- `index.html` introduces Alpha Tech and features its services.
- `about.html` introduces the team and includes their educational background.
- `contact.html` provides the email contact, location, and a second services overview.

## Design direction

The site uses a calm editorial style: warm off-white backgrounds, deep forest-green accents, generous spacing, serif italic highlights, and compact uppercase section labels. Shared styles live in `css/style.css`.

- **Palette:** paper `#f7f7f2`, ink `#1d2924`, forest `#355d4c`, and pale sage `#e9eee7`.
- **Typography:** Manrope for display headings and DM Sans for body text, with system fallbacks. Google Fonts load when internet access is available.
- **Responsive layout:** grids adapt for tablet and mobile widths, with stylesheet breakpoints at 900px, 640px, and 390px.
- **Accessibility:** semantic page sections, descriptive image text, visible keyboard focus, and reduced-motion support.

## Services

Services are presented on the homepage and contact page: website design, responsive layouts, content structure, and website refreshes.

## Images and team profiles

Images currently in `images/`:

- `Image1.jpg` is the current homepage image, showing collaborators reviewing a website together. See [HERO_image.md](./HERO_image.md) for a generation prompt for a future replacement.
- `member1.jpg` is Amos Lagat's profile photo.
- `member2.jpg` is Blessing Wisdom's profile photo.

The other team profiles use initials until their approved photos are available. When adding a portrait, place it in `images/` and update its profile in `about.html` with an image, a descriptive `alt` text, and a link to the full-size file. Replace the eighth member's placeholder name when confirmed.

## Team role profiles

The team page presents a proposed organizational role model, ordered by responsibility. Role titles and descriptions are illustrative rather than confirmed appointments; verify them with the team before presenting them as formal positions.

## Contact and location

The contact form was removed because the site has no message-receiving backend. The contact page currently links to the team email and lists the provided Kakamega postal location. Only publish a phone or WhatsApp link once the complete, verified business number is available.

## Run locally

Open `index.html` in a browser. The site uses plain HTML and CSS and has no build step or package dependencies.
