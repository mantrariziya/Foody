# Foody

[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)](https://jquery.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

A responsive organic food website template built with HTML5, CSS3, Bootstrap 5, and jQuery.

![Foody Preview](organic-food-website-template.jpg)

## Why This Project?

Most food business websites require a clean, fast, and mobile-friendly frontend without a backend dependency. Foody provides a fully static, production-ready template for organic food brands — covering product listings, testimonials, blog, and contact sections out of the box.

## Features

| Feature | Description |
|---|---|
| Hero Carousel | Auto-sliding banner with two slides |
| Product Tabs | Filterable product grid (Vegetable, Fruits, Fresh) |
| Features Section | Three-column icon-based feature highlights |
| Testimonials | Owl Carousel-powered customer reviews |
| Blog Section | Three-column latest blog layout |
| Scroll Animations | WOW.js + Animate.css entrance effects |
| Back to Top | Smooth scroll button |
| Responsive Navbar | Collapsible nav with top info bar |
| Newsletter Form | Email signup input in footer |

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 / SCSS | Styling and layout |
| Bootstrap 5.0 | Responsive grid and components |
| jQuery 3.4.1 | DOM manipulation and carousel init |
| Owl Carousel | Testimonial slider |
| WOW.js | Scroll-triggered animations |
| Animate.css | CSS animation library |
| Font Awesome 5 | Icons |
| Bootstrap Icons 1.4 | Additional icons |
| Google Fonts | Open Sans + Lora typography |

## Project Structure

```
Foody/
├── css/
│   ├── bootstrap.min.css
│   └── style.css
├── img/
│   ├── carousel-1.jpg / carousel-2.jpg
│   ├── about.jpg
│   ├── icon-1.png / icon-2.png / icon-3.png
│   ├── product-1.jpg ... product-8.jpg
│   ├── blog-1.jpg / blog-2.jpg / blog-3.jpg
│   └── testimonial-1.jpg ... testimonial-4.jpg
├── js/
│   └── main.js
├── lib/
│   ├── animate/
│   ├── easing/
│   ├── owlcarousel/
│   ├── waypoints/
│   └── wow/
├── scss/
│   └── bootstrap/
├── index.html
├── about.html
├── product.html
├── blog.html
├── feature.html
├── testimonial.html
├── contact.html
├── 404.html
├── .gitignore
├── LICENSE
└── README.md
```

## Pages

| Page | File |
|---|---|
| Home | `index.html` |
| About Us | `about.html` |
| Products | `product.html` |
| Blog | `blog.html` |
| Features | `feature.html` |
| Testimonials | `testimonial.html` |
| Contact | `contact.html` |
| 404 | `404.html` |

## Getting Started

```bash
# Clone the repository
git clone https://github.com/mantrariziya/Foody.git

cd Foody
```

Open `index.html` directly in your browser — no build step or server required.

For live reload during development:

```bash
# Using VS Code Live Server extension
# Right-click index.html → Open with Live Server
```

## Security

- No backend, no database — fully static site
- No API keys or credentials used
- All external CDN resources loaded over HTTPS

## Roadmap

- Add working contact form (EmailJS or Formspree)
- Add cart functionality with localStorage
- Convert to a React or Next.js component-based version
- Add dark mode toggle

## Author

[![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
[![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
