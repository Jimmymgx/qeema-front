# qeema-front

Static multi-page marketing site for Qeematech, deployed to `new.qeematech.net`.

## Structure

```
index.html          Homepage
about.html           About page
services.html        Services hub
services/            9 bespoke service landing pages (web design, mobile apps, hosting, ecommerce, SEO, marketing, custom dev, CRM, ERP)
work.html            Work/portfolio hub
work/                7 work category pages
blog.html            Blog hub
blog/                Blog posts
contact.html         Contact page
```

24 pages total. Pure HTML/CSS/JS, no build step required to serve.

## Deployment

The live site at `new.qeematech.net` is a Git checkout on the cPanel server. To deploy an update:

```
git add .
git commit -m "..."
git push origin main
```

Then on the server (cPanel Terminal), pull the change into the site directory:

```
cd ~/new.qeematech.net
git pull origin main
```
