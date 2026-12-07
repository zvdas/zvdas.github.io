# zvdas.com: developer portfolio

Source for the portfolio site of Judeson Brian Rodriguez, a full-stack developer and former Technical Lead in Bengaluru.

**Live site:** [zvdas.com](https://zvdas.com)

The site covers my work experience and projects, from early learning projects to production work. For what I'm building now, see my [GitHub profile](https://github.com/zvdas) and the build-in-public log for this site in [JOURNEY.md](JOURNEY.md).

## Technology

- Angular 13, TypeScript and RxJS
- Bootstrap 5 and Bootstrap Icons
- GitHub Actions and GitHub Pages

## Run it locally

Use Node.js 16, because Angular 13 doesn't support newer versions.

```bash
git clone https://github.com/zvdas/zvdas.github.io.git
cd zvdas.github.io
npm ci --legacy-peer-deps
npm start
```

Then open http://localhost:4200/.

`--legacy-peer-deps` is needed because one dependency declares a newer Angular peer version than the site uses.

## Build and deploy

```bash
npm run build
```

The build goes to `docs/`. On every push to `main`, GitHub Actions builds the site and deploys it to GitHub Pages, where it's served at the custom domain zvdas.com. Pull requests are built but not deployed.

## Planned updates

The site is on an older Angular version and uses hash-based URLs (`/#/…`), which hurts search visibility. Planned, in order:

- [ ] Upgrade Angular one major version at a time to the current release
- [ ] Switch from hash routing to path routing, with redirects for old `#/` links
- [ ] Prerender every route to static HTML
- [ ] Unique title, description and canonical URL per page
- [ ] `robots.txt`, `sitemap.xml` and a real 404 page

## Contact

- Portfolio: [zvdas.com](https://zvdas.com)
- GitHub: [github.com/zvdas](https://github.com/zvdas)
- LinkedIn: [linkedin.com/in/zvdas](https://www.linkedin.com/in/zvdas)
