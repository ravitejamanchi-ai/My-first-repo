# My First Repo

## Daybreak Coffee

Open [home.html](./home.html) in a modern browser. This responsive, single-page
coffee-shop site includes category filters, a shopping bag with quantity controls,
and a name-based demo checkout.

Orders are kept in memory for the current page session only. They are not sent to
a shop, saved after a reload, or charged. Real ordering requires a backend.
Prices are in USD. Original menu illustrations are stored in [images](./images/)
and work offline, including in the shopping bag. Keep that folder alongside
`home.html`. Google Fonts and the hero/story photographs from Unsplash still
require an internet connection.

Open [about.html](./about.html) for the company story, a coffee-making hero
illustration, and testimonials. The hero image is local and works offline.
Both page headers link Home to `home.html` and Our story to `about.html`,
with the current page highlighted.
The shared [header stylesheet](./header.css) keeps both headers visually
consistent. On the story page, Your bag opens the homepage shopping bag.
Testimonial names, quotes, and ratings are illustrative demo content; replace
them with permissioned, genuine customer reviews before publishing.
The testimonial carousel displays three compact cards side by side on desktop
and one readable card at a time on screens up to 760px wide. Use its previous/next
buttons or the left/right arrow keys while a carousel button is focused.
Navigation rotates the card order and wraps at either end; without JavaScript,
all testimonials remain visible.
