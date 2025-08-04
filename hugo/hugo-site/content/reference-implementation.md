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
│   │   ├── header.html
│   │   ├── footer.html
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

Create a `config.toml` file for your Hugo site configuration:

```toml
baseURL = "http://example.com/"
languageCode = "en-us"
title = "S-CORE"
theme = "my-hugo-theme"
```

### 2. `layouts/_default/baseof.html`

This file will serve as the base layout for your pages:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=4, user-scalable=yes" />
    <title>{{ .Title }} - S-CORE</title>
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
    {{ partial "header.html" . }}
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

This file will be used for single content pages (like blog posts):

```html
{{ define "main" }}
    <article>
        <header>
            <h1>{{ .Title }}</h1>
            <time datetime="{{ .Date }}">{{ .Date.Format "2 Jan 2006" }}</time>
        </header>
        <div>
            {{ .Content }}
        </div>
    </article>
{{ end }}
```

### 4. `layouts/_default/list.html`

This file will be used for listing pages (like blog lists):

```html
{{ define "main" }}
    <h1>{{ .Title }}</h1>
    <ul>
        {{ range .Pages }}
            <li><a href="{{ .Permalink }}">{{ .Title }}</a></li>
        {{ end }}
    </ul>
{{ end }}
```

### 5. `layouts/partials/header.html`

This file will contain the header and navigation:

```html
<header class="main-pages-header">
    <nav class="navbar navbar-expand-xl navbar-light bg-light">
        <div class="container">
            <a class="navbar-brand" href="{{ "/" | relURL }}">
                <img src="{{ "images/icons/logo.svg" | relURL }}" alt="Logo" />
                <span>S-CORE</span>
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNavDropdown">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNavDropdown">
                <ul class="navbar-nav">
                    <li class="nav-item"><a class="nav-link" href="{{ "/docs" | relURL }}">Docs</a></li>
                    <li class="nav-item"><a class="nav-link" href="{{ "/about-us" | relURL }}">About Us</a></li>
                    <li class="nav-item"><a class="nav-link" href="{{ "/blog" | relURL }}">Blog</a></li>
                </ul>
            </div>
        </div>
    </nav>
</header>
```

### 6. `layouts/partials/footer.html`

This file will contain the footer:

```html
<footer class="footer-section">
    <div class="container">
        <div class="row">
            <div class="col-12 text-start">
                <span>All Right Reserved For Eclipse © 2024</span>
            </div>
        </div>
        <div class="row">
            <div class="col-12 col-md-auto d-flex justify-content-start gap-3">
                <a href="{{ "/terms" | relURL }}">Terms and Conditions</a>
                <a href="{{ "/privacy" | relURL }}">Privacy Policy</a>
            </div>
        </div>
    </div>
</footer>
```

### 7. Static Files

Place your CSS, JS, and image files in the `static` directory according to the structure you have in your original project.

### 8. Content Files

Create content files in the `content` directory for your pages, such as:

- `content/docs.md`
- `content/about-us.md`
- `content/blog.md`

Each of these files can contain front matter and content that will be rendered using the templates you've created.

### Example Content File (`content/about-us.md`)

```markdown
---
title: "About Us"
date: 2024-02-14
---

## About S-CORE

S-CORE is backed by a diverse network of leading automotive companies, technology providers, and open-source contributors. These members play a vital role in driving innovation, shaping the platform’s direction, and ensuring its success across real-world applications.
```

### Running Your Hugo Site

1. Navigate to your Hugo site directory.
2. Run `hugo server` to start the local server.
3. Open your browser and go to `http://localhost:1313` to see your site.

This structure provides a solid foundation for your Hugo theme based on the HTML files you provided. You can further customize and expand upon it as needed.