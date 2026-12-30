# Kerry Severin — static site

This repository is a self-contained static rebuild of [https://kerryseverin.com/](https://kerryseverin.com/). Pages, styles, scripts, fonts, and media are stored locally. Internal links point at the matching HTML files.

## Open locally

From the repository root:

```bash
python3 -m http.server 8080
```

Then visit [http://localhost:8080/](http://localhost:8080/).

Opening `index.html` directly from disk can break relative CSS, fonts, and scripts, so use a local server.

## Pages

| Live URL | Local file |
| --- | --- |
| `/` | `index.html` |
| `/community-leadership/` | `community-leadership/index.html` |
| `/speaking-workshops/` | `speaking-workshops/index.html` |
| `/branding/` | `branding/index.html` |
| `/advertising-campaigns/` | `advertising-campaigns/index.html` |
| `/website-design/` | `website-design/index.html` |
| `/community/` | `community/index.html` |
| `/hello-world/` | `hello-world/index.html` |
| `/publishing-process/` | `publishing-process/index.html` |
| `/advance-search/` | `advance-search/index.html` |
| `/document-editor/` | `document-editor/index.html` |
| `/data-visualization/` | `data-visualization/index.html` |
| `/sample-page/` | `sample-page/index.html` |
| `/services/` | `services/index.html` |
| `/portfolio/` | `portfolio/index.html` |
| `/contact/` | `contact/index.html` |
| `/about/` | `about/index.html` |
| `/case-studies/` | `case-studies/index.html` |
| `/online-education-resource-platform/` | `online-education-resource-platform/index.html` |
| `/test/` | `test/index.html` |
| `/category/uncategorized/` | `category/uncategorized/index.html` |
| `/category/ui-ux-case-studies/` | `category/ui-ux-case-studies/index.html` |
| `/author/webadmin/` | `author/webadmin/index.html` |

`404.html` is the live site’s not-found page.

## Notes

- The live navigation item **UX Case Studies** opens [https://ux.kerryseverin.com/](https://ux.kerryseverin.com/), which is password-protected and is not part of this static copy.
- Some older WordPress URLs are still public on the live site even though they are not in the main menu. They are included here so the rebuild matches every reachable public page.
- Several of those older URLs (`/about/`, `/contact/`, `/services/`, `/portfolio/`, `/case-studies/`, `/online-education-resource-platform/`, `/sample-page/`, `/test/`) are served by the live site without the current theme wrapper. This rebuild keeps that same markup.
- The advertising gallery on the live site can reshuffle item order between visits. This copy keeps the order captured from the live page.
