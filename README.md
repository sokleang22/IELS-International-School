# IELS – International English Language School (website)

Frontend-only site: HTML, CSS and vanilla JavaScript. No build step.

## Run
Open `index.html` in a browser (internet needed for Google Fonts and Font Awesome).

## Edit your content
- **School text, contact details, map:** `index.html` (search "Your school address here", `+855 00 000 000`, `info@iels.example`).
- **Courses, computer/AI topics, facilities, student life, teachers, achievements, stats, social names:** arrays at the top of `js/main.js`.
- **Slideshow photos:** `HERO_SLIDES` and `GALLERY_SLIDES` in `slideshow.js`; **gallery photos:** `GALLERY` in `gallery.js`. Slideshow speed: `delay` (milliseconds).
- **Social links:** replace each `href="#"` (they open in new tabs).
- **Google Maps:** in Google Maps choose Share > Embed a map, then paste the `<iframe>` over the `.map` box in `index.html`.
- **Colours:** variables at the top of `style.css`.

## Photos
Until real photos exist, each image shows a blue gradient with an icon. Add a `.jpg` with the same file name to the matching `assets/images/` folder (for example `assets/images/school/building.jpg`, `assets/images/facilities/school-building.jpg`) and it appears automatically.

## Notes
- The contact form is a demo. It validates input and shows a success message but sends nothing. Use a backend or form service to receive messages.
- Teacher names, achievements, numbers and AI topics are samples. Add only verified information; do not claim AI courses or certificates IELS does not offer.
