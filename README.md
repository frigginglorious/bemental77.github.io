# bemental77.github.io

A personal GitHub Pages website template for hosting static web content.

## Overview

This repository serves as a GitHub Pages site template, providing a quick and easy way to deploy personal websites, portfolios, or project documentation using GitHub's free hosting service.

## Features

- **Free Hosting**: Leverage GitHub Pages for zero-cost web hosting
- **Custom Domain Support**: Configure your own domain name
- **Automatic Deployment**: Changes pushed to the repository are automatically deployed
- **HTTPS Enabled**: Secure connections out of the box
- **Version Controlled**: Full history of all website changes

## Tech Stack

- HTML5
- CSS3
- JavaScript (optional)
- GitHub Pages

## Getting Started

### Prerequisites

- A GitHub account
- Basic knowledge of HTML/CSS
- Git installed on your local machine

### Installation

1. Fork this repository to your GitHub account
2. Clone your forked repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/bemental77.github.io.git
   ```
3. Navigate to the project directory:
   ```bash
   cd bemental77.github.io
   ```

### Usage

1. Create your `index.html` file in the root directory
2. Add your CSS stylesheets and JavaScript files as needed
3. Commit and push your changes:
   ```bash
   git add .
   git commit -m "Add website content"
   git push origin main
   ```
4. Wait approximately 5 minutes for GitHub Pages to deploy
5. Visit your site at `https://YOUR_USERNAME.github.io`

## Project Structure

```
bemental77.github.io/
├── index.html          # Main entry point (create this)
├── css/                # Stylesheets (optional)
│   └── style.css
├── js/                 # JavaScript files (optional)
│   └── main.js
├── images/             # Image assets (optional)
└── README.md           # This file
```

## Deployment

GitHub Pages automatically deploys your site when you push changes to the `main` branch. The deployment typically takes 1-5 minutes to complete.

### Custom Domain Setup

1. Go to your repository Settings
2. Navigate to "Pages" section
3. Enter your custom domain under "Custom domain"
4. Create a CNAME file in your repository root with your domain name

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Setting up a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
