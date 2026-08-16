# StepAtlas Website

Static website for StepAtlas, ready for GitHub Pages.

## Included

- `index.html` - Home page
- `privacy/index.html` - Privacy Policy
- `support/index.html` - Support page
- `assets/styles.css` - Shared styling
- `assets/images/` - Local StepAtlas screenshots
- `CNAME` - Custom domain setting for `stepatlas.bellfam.net`

## Publish on GitHub Pages

1. Create a new GitHub repository named `stepatlas-site`.
2. Upload everything from this folder into the repository.
3. In GitHub, open the repository settings.
4. Go to **Pages**.
5. Under **Build and deployment**, choose:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/ root**
6. Save.

GitHub will publish the site after a short wait.

## Connect `stepatlas.bellfam.net`

The included `CNAME` file tells GitHub Pages to use:

```text
stepatlas.bellfam.net
```

At the place where you manage DNS for `bellfam.net`, add this record:

```text
Type: CNAME
Name: stepatlas
Value: your-github-username.github.io
```

Replace `your-github-username` with your actual GitHub username.

After DNS updates, return to **Settings > Pages** in GitHub and confirm the custom domain is `stepatlas.bellfam.net`. Turn on **Enforce HTTPS** once GitHub allows it.

## App Store URLs

Use these URLs in App Store Connect:

```text
https://stepatlas.bellfam.net/privacy/
https://stepatlas.bellfam.net/support/
```
