### Directory Structure
First, ensure your Hugo project has the following directory structure:

```
/your-hugo-site/
├── archetypes/
├── assets/
├── content/
├── layouts/
│   ├── _default/
│   │   ├── baseof.html
│   │   ├── single.html
│   │   └── list.html
│   ├── partials/
│   │   ├── footer.html
│   │   ├── header.html
│   │   └── navbar.html
│   └── docs/
│       └── docs.html
├── static/
│   ├── css/
│   ├── images/
│   └── js/
└── config.toml
```

### Step 1: Create `baseof.html`
This file will serve as the base layout for all pages.

```html
<!-- layouts/_default/baseof.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=4, user-scalable=yes" />
    <meta charset="utf-8" />
    <title>{{ .Title }} - S-CORE</title>
    <meta name="description" content="{{ .Params.description }}" />
    <link rel="icon" href="{{ "images/icons/favicon.ico" | relURL }}" type="image/x-icon" />
    <link rel="stylesheet" href="{{ "css/bootstrap.min.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/loading.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/navbar.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/globals.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/footer.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/styleguide.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/docs.css" | relURL }}" />
    {{ block "head" . }}{{ end }}
</head>
<body>
    {{ partial "header.html" . }}
    <main class="main-section p-0 min-vh-100 d-flex flex-column">
        {{ block "main" . }}{{ end }}
    </main>
    {{ partial "footer.html" . }}
    <div id="loading-screen">
        <img src="{{ "images/icons/logo.svg" | relURL }}" alt="Logo" class="loading-logo" />
    </div>
    <script src="{{ "js/jquery-3.7.1.min.js" | relURL }}"></script>
    <script src="{{ "js/bootstrap.min.js" | relURL }}"></script>
    <script src="{{ "js/loading.js" | relURL }}"></script>
    {{ block "scripts" . }}{{ end }}
</body>
</html>
```

### Step 2: Create `header.html`
This file will contain the header and navigation.

```html
<!-- layouts/partials/header.html -->
<header class="main-pages-header w-100">
    <nav class="navbar navbar-expand-xl navbar-light bg-light frame w-100" style="min-height: 64px">
        <div class="container px-3">
            <div class="navbar-content">
                <a class="navbar-brand d-flex align-items-center logo" href="{{ "/" | relURL }}">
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
                        <li class="nav-item"><a class="nav-link" href="{{ "/docs/" | relURL }}">Docs</a></li>
                        <li class="nav-item"><a class="nav-link" href="{{ "/about/" | relURL }}">About Us</a></li>
                        <li class="nav-item"><a class="nav-link" href="{{ "/blog/" | relURL }}">Blog</a></li>
                    </ul>
                    <div class="search-form-container d-flex align-items-center gap-2">
                        <form class="d-flex search-form" role="search"></form>
                        <a aria-label="Visit our GitHub" href="https://github.com/your-repo"></a>
                    </div>
                </div>
            </div>
        </div>
    </nav>
</header>
```

### Step 3: Create `footer.html`
This file will contain the footer.

```html
<!-- layouts/partials/footer.html -->
<footer class="footer-section">
    <div class="container">
        <div class="row justify-content-start mb-3">
            <div class="col-12 text-start">
                <span class="footer-copyright fw-bold text-white">All Right Reserved For Eclipse © 2024</span>
            </div>
        </div>
        <div class="row justify-content-start">
            <div class="col-12 col-md-auto d-flex justify-content-start gap-3">
                <a href="{{ "/terms/" | relURL }}">Terms and Conditions</a>
                <a href="{{ "/privacy/" | relURL }}">Privacy Policy</a>
            </div>
        </div>
    </div>
</footer>
```

### Step 4: Create `docs.html`
This file will be used for the documentation page.

```html
<!-- layouts/docs/docs.html -->
{{ define "main" }}
<section class="esc-section esc-roadmap-1-container-section">
    <div class="container">
        <h2 class="h2 fw-semibold">S-Core Project Roadmap</h2>
        <p>Your content here...</p>
    </div>
</section>
{{ end }}
```

### Step 5: Create `single.html` for Blog Details
This file will be used for individual blog posts.

```html
<!-- layouts/_default/single.html -->
{{ define "main" }}
<section class="esc-section esc-news-details-container-section min-vh-100">
    <div class="container">
        <h2 class="h2 text-white">{{ .Title }}</h2>
        <p>{{ .Content }}</p>
    </div>
</section>
{{ end }}
```

### Step 6: Create `about-us.html`
This file will be used for the About Us page.

```html
<!-- layouts/about-us/about-us.html -->
{{ define "main" }}
<section class="esc-section esc-who-we-are-container-section">
    <div class="container">
        <h2 class="h2 text-white">About Us</h2>
        <p>Your content here...</p>
    </div>
</section>
{{ end }}
```

### Step 7: Update `config.toml`
Make sure to set the parameters in your `config.toml` file.

```toml
baseURL = "http://example.com/"
languageCode = "en-us"
title = "S-CORE"
theme = "your-theme-name"

[params]
  description = "From Proprietary To Open Source The industry has long tackled software challenges independently – often duplicating efforts and building closed, incompatible systems."
```

### Step 8: Add Static Files
Place your CSS, JS, and image files in the `static` directory as per the paths used in the templates.

### Final Note
This is a basic structure to get you started. You may need to adjust the content and styles according to your specific needs and the original HTML files. Additionally, you can create more partials for other reusable components as needed.