# CricketFeverZone

A front-end web project repository. **The current default-branch homepage is titled “Giftify” and presents a personalized-gifts storefront concept**, while the repository name and the additional `cricket.html` page refer to cricket. This README documents the files as they currently exist rather than assuming the repository represents one finished product.

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Font_Awesome-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white" alt="Font Awesome">
</p>

## Current contents

### Homepage — Giftify concept

The root `index.html` is a responsive storefront-style landing page with:

- Personalized-gift hero section and promotional banner
- Product category and featured-product sections
- “How it works” content
- Customer testimonial and FAQ sections
- Responsive navigation and scroll-based visual effects

### Cricket page

The `cricket.html` file is a separate cricket series/match display page. It contains browser-side requests to the Cricbuzz Cricket API through RapidAPI and currently targets an IPL 2024 series.

## Technology

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure |
| CSS3 | Layout, responsive styling, and animations |
| JavaScript | Browser-side interactions and API requests |
| Font Awesome | Icons |
| Google Fonts | Typography |

## Run locally

The pages are static HTML files.

1. Clone the repository:
   ```bash
   git clone https://github.com/NaveenDavis/CricketFeverZone.git
   cd CricketFeverZone
   ```
2. Open `index.html` in a browser to view the current homepage.
3. Open `cricket.html` to view the separate cricket page.

## Repository structure

```text
CricketFeverZone/
├── index.html
├── cricket.html
├── backgroundlap.jpg
├── Cricfeverhomepagelapbackground1.png
├── Cricfeverhomepagemobbackground1.png
└── logo.jpeg
```

## Security note

The cricket page currently contains a RapidAPI credential directly in client-side JavaScript. **Treat that credential as exposed:** revoke or rotate it in RapidAPI, remove it from the source, and move authenticated API calls behind a server-side endpoint using an environment variable. Do not commit API keys or other secrets to a public repository.

## Suggested cleanup

- Decide whether this repository should be a cricket project or the Giftify storefront, then align the repository name, homepage, and documentation.
- Review the cricket page's hard-coded IPL 2024 series reference and API integration before describing it as a live cricket application.

## Author

**Naveen Davis** · [GitHub](https://github.com/NaveenDavis) · [LinkedIn](https://www.linkedin.com/in/naveendavis/)
