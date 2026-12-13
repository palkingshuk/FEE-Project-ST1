# FEE Project ST1: Strata Home Page

A single-page front-end practice project for commercial property investment. It is modelled on Strata (strataprop.com) and reuses that company's name, text and logos. It is a student project, not the company's official website.

The later version, with working links and three more pages, is in [FEE-Project](https://github.com/palkingshuk/FEE-Project).

## What is on the page

- Navigation bar and hero section with a typing text effect
- Sample property card with yield, asset value and targeted IRR
- Press logos, an embedded YouTube video and a list of advantages
- Track record, backers and tenants
- Footer with links, an embedded Google map and a disclaimer

## Tech used

HTML, CSS, [Typed.js](https://github.com/mattboldt/typed.js) and Font Awesome (both loaded from the web).

## How to run

```bash
git clone https://github.com/palkingshuk/FEE-Project-ST1.git
```

Open `index.html` in a browser. There is nothing to install.

## Known limitations

- The buttons and menu links are placeholders and do not go anywhere.
- Most logos and icons load from Strata's servers, so the page needs internet access. Images will break if those files are moved.
- The layout has no media queries, so it is not adapted for small screens.
- The images in the root folder are duplicates. The page uses the ones in `Images/`.
