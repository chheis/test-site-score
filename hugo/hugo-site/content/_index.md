### Directory Structure

```
my-hugo-theme/
├── layouts/
│   ├── _default/
│   │   ├── baseof.html
│   │   ├── single.html
│   │   └── list.html
│   ├── partials/
│   │   ├── header.html
│   │   └── footer.html
│   ├── docs/
│   │   └── docs.html
│   ├── blog/
│   │   └── blog-details.html
│   └── about/
│       └── about-us.html
└── static/
    ├── css/
    ├── images/
    └── js/
```

### 1. `layouts/_default/baseof.html`

This is the base layout that all other templates will extend.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=4, user-scalable=yes" />
    <meta charset="utf-8" />
    <title>{{ .Title }}</title>
    <meta name="description" content="{{ .Params.description }}" />
    <link rel="icon" href="{{ "images/icons/favicon.ico" | relURL }}" type="image/x-icon" />
    <link rel="stylesheet" href="{{ "css/bootstrap.min.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/loading.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/navbar.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/globals.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/footer.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/styleguide.css" | relURL }}" />
    {{ block "styles" . }}{{ end }}
</head>
<body>
    {{ partial "header.html" . }}
    <main class="main-section p-0 min-vh-100 d-flex flex-column">
        {{ block "main" . }}{{ end }}
    </main>
    {{ partial "footer.html" . }}
    <script src="{{ "js/jquery-3.7.1.min.js" | relURL }}"></script>
    <script src="{{ "js/bootstrap.min.js" | relURL }}"></script>
    {{ block "scripts" . }}{{ end }}
</body>
</html>
```

### 2. `layouts/partials/header.html`

This is the header partial.

```html
<header class="main-pages-header w-100">
    <nav class="navbar navbar-expand-xl navbar-light bg-light frame w-100" style="min-height: 64px">
        <div class="container px-3">
            <div class="navbar-content">
                <a class="navbar-brand d-flex align-items-center logo" href="{{ "index.html" | relURL }}">
                    <div class="logo-icon me-0">
                        <img class="logo-text" src="{{ "images/icons/logo.svg" | relURL }}" alt="Logo" />
                    </div>
                    <span class="logo-title h1 mb-0 fw-semibold">S-CORE</span>
                </a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNavDropdown" aria-controls="navbarNavDropdown" aria-expanded="false" aria-label="Toggle navigation">
                    <span class="navbar-toggler-icon"></span>
                </button>
                <div class="collapse navbar-collapse" id="navbarNavDropdown">
                    <ul class="navbar-nav me-auto mb-2 mb-lg-0 navigation-links">
                        <!-- Add navigation links here -->
                    </ul>
                    <div class="search-form-container d-flex align-items-center gap-2">
                        <form class="d-flex search-form" role="search">
                            <!-- Search form -->
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </nav>
</header>
```

### 3. `layouts/partials/footer.html`

This is the footer partial.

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

### 4. `layouts/_default/single.html`

This layout is for single pages like blog details and about us.

```html
{{ define "main" }}
    <section class="esc-section esc-news-details-container-section min-vh-100">
        <div class="container">
            <h2 class="h2 text-white">{{ .Title }}</h2>
            <div class="blog-item-content">
                <div class="top-pick-date d-flex align-items-center gap-2 mb-3">
                    <span class="icon d-flex align-items-center">
                        <img src="{{ "images/icons/calendar.svg" | relURL }}" alt="" />
                    </span>
                    <span class="date">{{ .Date.Format "2 Jan, 2006" }}</span>
                </div>
                {{ .Content }}
            </div>
        </div>
    </section>
{{ end }}
```

### 5. `layouts/docs/docs.html`

This layout is for the documentation page.

```html
{{ define "main" }}
    <section class="esc-section esc-roadmap-1-container-section">
        <div class="container">
            <h2 class="h2 fw-semibold">S-Core Project Roadmap</h2>
            <!-- Add roadmap content here -->
        </div>
    </section>
{{ end }}
```

### 6. `layouts/blog/blog-details.html`

This layout is for the blog details page.

```html
{{ define "main" }}
    <section class="esc-section esc-news-details-container-section min-vh-100">
        <div class="container">
            <h2 class="h2 text-white">{{ .Title }}</h2>
            <div class="blog-item-content">
                <div class="top-pick-date d-flex align-items-center gap-2 mb-3">
                    <span class="icon d-flex align-items-center">
                        <img src="{{ "images/icons/calendar.svg" | relURL }}" alt="" />
                    </span>
                    <span class="date">{{ .Date.Format "2 Jan, 2006" }}</span>
                </div>
                {{ .Content }}
            </div>
        </div>
    </section>
{{ end }}
```

### 7. `layouts/about/about-us.html`

This layout is for the about us page.

```html
{{ define "main" }}
    <section class="esc-section esc-who-we-are-container-section">
        <div class="container">
            <h2 class="h2 text-white">About Us</h2>
            <p>Content about the organization goes here.</p>
        </div>
    </section>
{{ end }}
```

### 8. Static Files

Place your CSS, JS, and image files in the `static` directory as per the original structure.

### Conclusion

This is a basic setup for a Hugo theme based on the provided HTML files. You can expand upon this by adding more features, styles, and functionalities as needed. Make sure to adjust the paths and content according to your specific requirements.