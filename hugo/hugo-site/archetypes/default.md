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
│   ├── docs/
│   │   └── docs.html
│   ├── blog/
│   │   └── blog-details.html
│   └── about/
│       └── about-us.html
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
<html lang="{{ .Lang }}">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=4, user-scalable=yes" />
    <title>{{ .Title }} | S-CORE</title>
    <link rel="icon" href="{{ "images/icons/favicon.ico" | relURL }}" type="image/x-icon" />
    <link rel="stylesheet" href="{{ "css/bootstrap.min.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/loading.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/navbar.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/globals.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/footer.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/styleguide.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/docs.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/news.css" | relURL }}" />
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
        <h1>{{ .Title }}</h1>
        <div>{{ .Content }}</div>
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
            <li><a href="{{ .RelPermalink }}">{{ .Title }}</a></li>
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
                    <li class="nav-item"><a class="nav-link" href="{{ "/docs/" | relURL }}">Docs</a></li>
                    <li class="nav-item"><a class="nav-link" href="{{ "/blog/" | relURL }}">Blog</a></li>
                    <li class="nav-item"><a class="nav-link" href="{{ "/about/" | relURL }}">About Us</a></li>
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
        <p>All Right Reserved For Eclipse © 2024</p>
        <a href="#">Terms and Conditions</a>
        <a href="#">Privacy Policy</a>
    </div>
</footer>
```

### 7. `layouts/docs/docs.html`

This file will be used for the documentation page:

```html
{{ define "main" }}
    <section>
        <h2>Docs</h2>
        <p>Your documentation content goes here.</p>
    </section>
{{ end }}
```

### 8. `layouts/blog/blog-details.html`

This file will be used for blog detail pages:

```html
{{ define "main" }}
    <section>
        <h2>{{ .Title }}</h2>
        <p>{{ .Date }}</p>
        <div>{{ .Content }}</div>
    </section>
{{ end }}
```

### 9. `layouts/about/about-us.html`

This file will be used for the About Us page:

```html
{{ define "main" }}
    <section>
        <h2>About Us</h2>
        <p>Information about the S-CORE project and its contributors.</p>
    </section>
{{ end }}
```

### 10. Static Files

Place your CSS, JS, and image files in the `static` directory as per the paths defined in the templates.

### Final Steps

1. Place your content files (Markdown files) in the `content` directory of your Hugo site.
2. Run your Hugo server using `hugo server` to see your site in action.

This structure provides a basic setup for your Hugo theme based on the HTML files you provided. You can further customize it according to your needs.