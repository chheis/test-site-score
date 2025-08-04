### Step 1: Create the Template Structure

1. **Create a new Hugo site** (if you haven't already):
   ```bash
   hugo new site my-hugo-site
   cd my-hugo-site
   ```

2. **Create a theme**:
   ```bash
   hugo new theme my-theme
   ```

3. **Create the necessary directories**:
   ```bash
   mkdir -p themes/my-theme/layouts/{partials,layouts,shortcodes}
   ```

### Step 2: Create the Base Template

Create a file named `baseof.html` in `themes/my-theme/layouts/`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=4, user-scalable=yes" />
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
    <link rel="stylesheet" href="{{ "css/news.css" | relURL }}" />
    <link rel="stylesheet" href="{{ "css/about-us.css" | relURL }}" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:ital,wght@0,100..700;1,100..700&display=swap" rel="stylesheet" />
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
    <script src="{{ "js/owl.carousel.min.js" | relURL }}"></script>
    <script src="{{ "js/loading.js" | relURL }}"></script>
</body>
</html>
```

### Step 3: Create Header and Footer Partials

**Header Partial** (`themes/my-theme/layouts/partials/header.html`):

```html
<header class="main-pages-header {{ .Params.headerClass }} w-100">
    <nav class="navbar navbar-expand-xl navbar-light bg-light frame w-100" style="min-height: 64px">
        <div class="container px-3">
            <div class="navbar-content">
                <a class="navbar-brand d-flex align-items-center logo" href="{{ "index.html" | relURL }}">
                    <img class="logo-text" src="{{ "images/icons/logo.svg" | relURL }}" alt="Logo" />
                    <span class="logo-title h1 mb-0 fw-semibold">S-CORE</span>
                </a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNavDropdown" aria-controls="navbarNavDropdown" aria-expanded="false" aria-label="Toggle navigation">
                    <span class="navbar-toggler-icon"></span>
                </button>
                <div class="collapse navbar-collapse" id="navbarNavDropdown">
                    <ul class="navbar-nav me-auto mb-2 mb-lg-0 navigation-links">
                        <!-- Add your navigation links here -->
                    </ul>
                    <div class="search-form-container d-flex align-items-center gap-2">
                        <form class="d-flex search-form" role="search">
                            <!-- Search form -->
                        </form>
                        <a aria-label="Visit our GitHub" href="#">
                            <!-- GitHub link -->
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </nav>
    <section class="pages-header-content w-100 flex-grow-1 d-flex align-items-end py-5">
        <div class="container">
            <div class="pages-title">
                <h2 class="h2 text-white">{{ .Title }}</h2>
            </div>
            <div class="bredcrumb-container">
                <nav aria-label="breadcrumb">
                    <ol class="breadcrumb mb-0">
                        <!-- Breadcrumbs -->
                    </ol>
                </nav>
            </div>
        </div>
    </section>
</header>
```

**Footer Partial** (`themes/my-theme/layouts/partials/footer.html`):

```html
<footer class="footer-section">
    <div class="container">
        <div class="row justify-content-start mb-3">
            <div class="col-12">
                <ul class="footer-links d-flex flex-wrap justify-content-start gap-3 mb-2 list-unstyled">
                    <!-- Footer links -->
                </ul>
            </div>
        </div>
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

For each of your pages (e.g., `about-us.html`, `blog-details.html`, etc.), create a corresponding layout file in `themes/my-theme/layouts/`:

**About Us Template** (`themes/my-theme/layouts/about-us.html`):

```html
{{ define "main" }}
<section class="esc-section esc-who-we-are-container-section">
    <div class="container">
        <div class="row w-100 g-4">
            <div class="col-12 col-xl-6">
                <div class="who-we-are-content">
                    <h2 class="h2 text-white">Who We Are</h2>
                    <p>Your content here...</p>
                </div>
            </div>
            <div class="col-12 col-xl-6">
                <div class="about-img-card">
                    <img src="{{ "images/about-us/about-image.jpg" | relURL }}" alt="About Us" />
                </div>
            </div>
        </div>
    </div>
</section>
{{ end }}
```

**Blog Details Template** (`themes/my-theme/layouts/blog-details.html`):

```html
{{ define "main" }}
<section class="esc-section esc-news-details-container-section min-vh-100">
    <div class="container">
        <div class="blog-item-content">
            <div class="top-pick-date d-flex align-items-center gap-2 mb-3">
                <span class="icon d-flex align-items-center">
                    <img src="{{ "images/icons/calendar.svg" | relURL }}" alt="" />
                </span>
                <span class="date">{{ .Date.Format "2 Jan, 2006" }}</span>
            </div>
            <h2 class="h2">{{ .Title }}</h2>
            <p>{{ .Content }}</p>
        </div>
    </div>
</section>
{{ end }}
```

### Step 5: Configure Your Site

In your `config.toml`, set the theme:

```toml
theme = "my-theme"
```

### Step 6: Add Content

Create content files in the `content` directory, such as `about-us.md` and `blog-details.md`, and fill them with the appropriate front matter and content.

### Example Content File (`content/about-us.md`):

```markdown
---
title: "About Us"
description: "Learn more about S-CORE."
headerClass: "about-page-header"
---

Your content goes here.
```

### Step 7: Run Your Hugo Site

Finally, run your Hugo site:

```bash
hugo server
```

This will start a local server, and you can view your site at `http://localhost:1313`.

### Conclusion

This is a basic structure to get you started with converting your HTML files into a Hugo template. You can expand upon this by adding more features, styles, and functionality as needed.