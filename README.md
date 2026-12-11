# UX Day Graz 2027

Website for UX Day Graz 2027, built with [Hugo](https://gohugo.io/). The site uses relative URLs so it can be deployed at the root of a domain or inside a subfolder such as `/uxday/2027/`.

## Requirements

- [Hugo Extended](https://gohugo.io/installation/)
- [Git](https://git-scm.com/)
- A modern web browser

Node.js is optional and is only needed for the local Decap CMS backend.

## Install Hugo

### Windows

Install Hugo Extended with WinGet:

```powershell
winget install Hugo.Hugo.Extended
```

### macOS

```bash
brew install hugo
```

### Linux

Follow the [official Hugo installation guide](https://gohugo.io/installation/linux/) and install the Extended edition.

Verify the installation:

```bash
hugo version
```

## Getting Started

Clone the repository and enter the project folder:

```bash
git clone <repository-url>
cd ux-graz-2027
```

Check that Hugo is installed:

```bash
hugo version
```

## Local Development

Start the development server:

```bash
hugo server
```

The site is available at [http://localhost:1313/](http://localhost:1313/). Hugo watches the source files and rebuilds the site automatically.

To include draft content:

```bash
hugo server --buildDrafts
```

## Build

Generate the static website:

```bash
hugo build
```

The generated site is written to `public/`. This folder is created by the build and is not stored in the repository.

## Project Structure

```text
ux-graz-2027/
├── hugo.toml                 # Hugo configuration
├── content/                  # Site content and generated sections
├── data/                     # Speaker and event data
├── layouts/                  # Hugo templates and partials
├── assets/                   # Assets processed by Hugo
├── static/                   # Files copied directly to public/
│   ├── admin/                # Decap CMS configuration
│   └── images/               # Speaker photos in AVIF format
├── i18n/                     # Translation resources
├── themes/                   # Available theme files
├── .github/workflows/        # GitHub Pages deployment workflow
└── public/                   # Generated output; ignored by Git
```

## Updating Content

Speaker information is stored in [`data/speakers.json`](data/speakers.json). Adding a speaker automatically creates a speaker page during the next Hugo build.

The Decap CMS is available at `/admin/` while the local server is running. To enable local CMS editing, run this in a second terminal:

```bash
npx decap-server
```

## Images

Speaker photos are served as AVIF. Convert new photos with [ImageMagick](https://imagemagick.org/):

```bash
magick photo.jpg -auto-orient -resize '800x800>' -strip -quality 60 photo.avif
```

Place the AVIF file in `static/images/` and update its filename in `data/speakers.json`.

## Hugo Configuration

The important settings in `hugo.toml` are:

```toml
locale = 'en-gb'
title = 'UX Day Graz 2027'
relativeURLs = true
disableKinds = ['taxonomy', 'term', 'RSS']
build.cleanDestinationDir.enable = true
removePathAccents = true
```

These settings produce relative links, remove unused taxonomy/RSS output, clean stale build files, and remove accents from generated paths.

## Deployment

Every push to the `main` branch triggers `.github/workflows/hugo.yml`. The workflow runs `hugo build --minify` and deploys the generated `public/` folder to GitHub Pages.

## Licence

This project is licensed under the [MIT Licence](LICENSE).
