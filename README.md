# My CV - Marcelo Barcelos

This is my personal CV page, built as part of a university assignment. It's a single-page site that covers my background, education, work experience and a contact form.


## What's in here

```
├── index.html         the main page
├── assets/
│   ├── css/style.css  all the styling
│   ├── js/main.js     scroll behaviour, typed animation, greeting
│   └── img/           photos, logos, flags etc.
├── README.md
├── .gitignore

```

## How to run it locally

Just clone the repo and open index.html in a browser, no build step needed.

```bash
git clone https://github.com/Marsehat/My-CV.git
cd My-CV
# open index.html in your browser
```

## What I used

- HTML5 with semantic elements (header, nav, main, section, footer)
- CSS with Flexbox for the layout and the contact form
- Bootstrap 5 for the grid and some components
- A few vendor libraries: AOS for scroll animations, Typed.js for the hero text, Waypoints for skill bar animations
- Vanilla JavaScript for the time-based greeting and the reading impairment zoom toggle

## Notes

The contact form uses Formspree so emails actually get sent without needing a backend.

The reading impairment toggle zooms the page in by 20% — I added it because I thought it was a nice accessibility touch.
