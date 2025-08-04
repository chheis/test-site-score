### Step 1: Create the Template Structure

1. **Create a new Hugo site** (if you haven't already):
   ```bash
   hugo new site my-hugo-site
   cd my-hugo-site
   ```

2. **Create a theme**:
   ```bash
   hugo new theme mytheme
   ```

3. **Create the necessary directories**:
   Inside your theme directory (`themes/mytheme`), create the following structure:
   ```
   themes/mytheme/
   ├── layouts/
   │   ├── _default/
   │   │   ├── baseof.html
   │   │   ├── single.html
   │   │   └── list.html
   │   ├── partials/
   │   │   ├── header.html
   │   │   ├── footer.html
   │   └── index.html
   ├── static/
   │   ├── css/
   │   ├── js/
   │   └── images/
   ```

### Step 2: Create the Base Template

**`baseof.html`** (in `layouts/_default/`):
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=4, user-scalable=yes" />
    <title>{{ .Title }}</title>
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
    <script src="{{ "js/jquery-3.7.1.min.js" | relURL }}"></script>
    <script src="{{ "js/bootstrap.min.js" | relURL }}"></script>
    <script src="{{ "js/loading.js" | relURL }}"></script>
    {{ block "scripts" . }}{{ end }}
</body>
</html>
```

### Step 3: Create Header and Footer Partials

**`header.html`** (in `layouts/partials/`):
```html
<header class="main-pages-header w-100">
    <nav class="navbar navbar-expand-xl navbar-light bg-light frame w-100" style="min-height: 64px">
        <div class="container px-3">
            <a class="navbar-brand d-flex align-items-center logo" href="{{ "/" | relURL }}">
                <img class="logo-text" src="{{ "images/icons/logo.svg" | relURL }}" alt="Logo" />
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
    </nav>
</header>
```

**`footer.html`** (in `layouts/partials/`):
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

### Step 4: Create Content Templates

**`single.html`** (for blog details in `layouts/_default/`):
```html
{{ define "main" }}
<section class="esc-section esc-news-details-container-section min-vh-100">
    <div class="container">
        <div class="blog-item-content">
            <h2 class="h2 text-white">{{ .Title }}</h2>
            <div class="top-pick-date d-flex align-items-center gap-2 mb-3">
                <span class="icon d-flex align-items-center">
                    <img src="{{ "images/icons/calendar.svg" | relURL }}" alt="" />
                </span>
                <span class="date">{{ .Date.Format "2 Jan, 2006" }}</span>
            </div>
            <div>{{ .Content }}</div>
        </div>
    </div>
</section>
{{ end }}
```

**`list.html`** (for docs or blog list in `layouts/_default/`):
```html
{{ define "main" }}
<section class="esc-section esc-documentation-container-section">
    <div class="container">
        <h2 class="h2 mb-3 fw-semibold">Documentation</h2>
        <ul>
            {{ range .Pages }}
            <li><a href="{{ .RelPermalink }}">{{ .Title }}</a></li>
            {{ end }}
        </ul>
    </div>
</section>
{{ end }}
```

### Step 5: Create Index Template

**`index.html`** (in `layouts/`):
```html
{{ define "main" }}
<section class="esc-section esc-home-container-section">
    <div class="container">
        <h2 class="h2 mb-3 fw-semibold">Welcome to S-CORE</h2>
        <p>Your content goes here.</p>
    </div>
</section>
{{ end }}
```

### Step 6: Add CSS and JS Files

Place your CSS and JS files in the `static/css` and `static/js` directories respectively.

### Step 7: Configure Your Site

In your `config.toml`, add parameters for your site:
```toml
baseURL = "http://example.com/"
languageCode = "en-us"
title = "S-CORE"
theme = "mytheme"

[params]
  description = "From Proprietary To Open Source The industry has long tackled software challenges independently – often duplicating efforts and building closed, incompatible systems."
```

### Step 8: Create Content

Create markdown files for your content in the `content` directory:
- `content/docs.md`
- `content/blog-details.md`
- `content/about-us.md`

### Step 9: Run Your Hugo Site

Finally, run your Hugo site:
```bash
hugo server
```

This will create a basic Hugo template structure based on the provided HTML files. You can further customize the templates and styles as needed.