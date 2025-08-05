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

Create a `baseof.html` file in `themes/my-theme/layouts/`:

```html
<!-- themes/my-theme/layouts/baseof.html -->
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

Create `header.html` in `themes/my-theme/layouts/partials/`:

```html
<!-- themes/my-theme/layouts/partials/header.html -->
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
            </div>
        </div>
    </nav>
</header>
```

Create `footer.html` in `themes/my-theme/layouts/partials/`:

```html
<!-- themes/my-theme/layouts/partials/footer.html -->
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

### Step 4: Create Specific Page Templates

1. **For the Docs Page**: Create `docs.html` in `themes/my-theme/layouts/`:

```html
<!-- themes/my-theme/layouts/docs.html -->
{{ define "main" }}
<section class="esc-section esc-roadmap-1-container-section">
    <div class="container">
        <h2 class="h2 fw-semibold">S-Core Project Roadmap</h2>
        <p>Your content here...</p>
    </div>
</section>
{{ end }}
```

2. **For the Blog Details Page**: Create `blog-details.html` in `themes/my-theme/layouts/`:

```html
<!-- themes/my-theme/layouts/blog-details.html -->
{{ define "main" }}
<section class="esc-section esc-news-details-container-section min-vh-100">
    <div class="container">
        <h2 class="h2 text-white">{{ .Title }}</h2>
        <p>{{ .Content }}</p>
    </div>
</section>
{{ end }}
```

3. **For the About Us Page**: Create `about-us.html` in `themes/my-theme/layouts/`:

```html
<!-- themes/my-theme/layouts/about-us.html -->
{{ define "main" }}
<section class="esc-section esc-who-we-are-container-section">
    <div class="container">
        <h2 class="h2 text-white">About Us</h2>
        <p>Your content here...</p>
    </div>
</section>
{{ end }}
```

### Step 5: Update the Config File

In your `config.toml`, set the theme:

```toml
theme = "my-theme"
```

### Step 6: Create Content Files

Create markdown files for each page in the `content` directory:

1. **Docs Page**: `content/docs.md`
2. **Blog Details Page**: `content/blog-details.md`
3. **About Us Page**: `content/about-us.md`

Each markdown file should have front matter like this:

```markdown
---
title: "Your Title"
description: "Your description here."
---
```

### Step 7: Run Your Hugo Site

Finally, run your Hugo site:

```bash
hugo server
```

Now you should have a basic Hugo template structure based on the provided HTML files. You can further customize the templates and styles as needed.