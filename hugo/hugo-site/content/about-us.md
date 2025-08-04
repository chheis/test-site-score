### Directory Structure

Here's a suggested directory structure for your Hugo theme:

```
my-hugo-theme/
├── layouts/
│   ├── _default/
│   │   ├── baseof.html
│   │   ├── single.html
│   │   └── list.html
│   ├── partials/
│   │   ├── footer.html
│   │   ├── header.html
│   │   └── navbar.html
│   └── shortcodes/
│       └── example.html
├── static/
│   ├── css/
│   ├── images/
│   └── js/
└── config.toml
```

### 1. `config.toml`

Create a `config.toml` file in the root of your theme:

```toml
baseURL = "http://example.com/"
languageCode = "en-us"
title = "S-CORE"
theme = "my-hugo-theme"
```

### 2. `layouts/_default/baseof.html`

This is the base layout that other templates will extend:

```html
<!DOCTYPE html>
<html lang="{{ .Lang }}">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=4, user-scalable=yes" />
    <title>{{ .Title }} | {{ .Site.Title }}</title>
    <link rel="icon" href="{{ "images/icons/favicon.ico" | relURL }}" type="image/x-icon" />
    <link rel="stylesheet" href="{{ "css/bootstrap.min.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/loading.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/navbar.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/globals.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/footer.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/styleguide.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/docs.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/news.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/about-us.css" | relURL }}" />
</head>
<body>
    {{ partial "navbar.html" . }}
    <main class="main-section p-0 min-vh-100 d-flex flex-column">
        {{ block "main" . }}{{ end }}
    </main>
    {{ partial "footer.html" . }}
    <script src="{{ "js/jquery-3.7.1.min.js" | relURL }}"></script>
    <script src="{{ "js/bootstrap.min.js" | relURL }}"></script>
    <script src="{{ "js/loading.js" | relURL }}"></script>
</body>
</html>
```

### 3. `layouts/_default/single.html`

This template is for single content pages (like blog posts):

```html
{{ define "main" }}
    <article>
        <header>
            <h1>{{ .Title }}</h1>
            <time datetime="{{ .Date }}">{{ .Date.Format "January 2, 2006" }}</time>
        </header>
        <div>
            {{ .Content }}
        </div>
    </article>
{{ end }}
```

### 4. `layouts/_default/list.html`

This template is for listing content (like blog lists):

```html
{{ define "main" }}
    <h1>{{ .Title }}</h1>
    <ul>
        {{ range .Pages }}
            <li>
                <a href="{{ .RelPermalink }}">{{ .Title }}</a>
                <time datetime="{{ .Date }}">{{ .Date.Format "January 2, 2006" }}</time>
            </li>
        {{ end }}
    </ul>
{{ end }}
```

### 5. `layouts/partials/navbar.html`

This is the navigation bar:

```html
<nav class="navbar navbar-expand-xl navbar-light bg-light frame w-100">
    <div class="container px-3">
        <a class="navbar-brand" href="{{ "/" | relURL }}">
            <img src="{{ "images/icons/logo.svg" | relURL }}" alt="Logo" />
            <span class="logo-title h1 mb-0 fw-semibold">S-CORE</span>
        </a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNavDropdown">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNavDropdown">
            <ul class="navbar-nav me-auto mb-2 mb-lg-0">
                <li class="nav-item"><a class="nav-link" href="{{ "docs.html" | relURL }}">Docs</a></li>
                <li class="nav-item"><a class="nav-link" href="{{ "about-us.html" | relURL }}">About Us</a></li>
                <li class="nav-item"><a class="nav-link" href="{{ "blog-details.html" | relURL }}">Blog</a></li>
            </ul>
        </div>
    </div>
</nav>
```

### 6. `layouts/partials/footer.html`

This is the footer:

```html
<footer class="footer-section">
    <div class="container">
        <div class="row justify-content-start mb-3">
            <div class="col-12 text-start">
                <span class="footer-copyright fw-bold text-white">All Right Reserved For Eclipse © 2024</span>
            </div>
        </div>
        <div class="row justify-content-start">
            <div class="col-12 col-md-auto d-flex justify-content-start gap-3">
                <a href="#">Terms and Conditions</a>
                <a href="#">Privacy Policy</a>
            </div>
        </div>
    </div>
</footer>
```

### 7. Static Files

Place your CSS, JS, and image files in the `static` directory according to the paths used in the templates.

### 8. Content Files

Create content files in the `content` directory of your Hugo site. For example:

- `content/docs.md`
- `content/about-us.md`
- `content/blog-details.md`

Each of these files can have front matter and content that will be rendered using the templates.

### Example Content File (`content/about-us.md`)

```markdown
---
title: "About Us"
date: 2024-02-14
---

## Who We Are

S-CORE is backed by a diverse network of leading automotive companies, technology providers, and open-source contributors. These members play a vital role in driving innovation, shaping the platform’s direction, and ensuring its success across real-world applications.
```

### Running Your Hugo Site

1. Navigate to your Hugo site directory.
2. Run `hugo server` to start the local server.
3. Open your browser and go to `http://localhost:1313` to see your site.

This structure provides a basic starting point for your Hugo theme based on the HTML files you provided. You can expand upon this by adding more features, styles, and content as needed.