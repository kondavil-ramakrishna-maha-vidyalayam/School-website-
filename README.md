# J/ Kondavil Ramakrishna Maha Vidyalayam — Official Website

Official school website of J/ Kondavil Ramakrishna Maha Vidyalayam, Jaffna, Sri Lanka.

**Live website:** https://kondavilramakrishnamv.edu.lk/

## 1. Project Overview

This project provides a responsive digital platform for the school to communicate institutional information, announcements, news, events, achievements, photographs and educational resources.

The website includes a content management system that allows authorized school staff to update selected content without modifying source code.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Dynamic content and interactions |
| Vite | Local development and production builds |
| Pages CMS | Content management |
| GitHub | Source control and repository management |
| Cloudflare Pages | Hosting and automatic deployment |
| Sharp | Gallery thumbnail optimization |

## 3. Website Features

- Responsive desktop, tablet and mobile layouts.
- School history and institutional information.
- Principal and deputy principal messages.
- Dynamic news, events and announcements.
- Photo gallery with high-resolution lightbox viewing.
- Automatically optimized gallery thumbnails.
- Downloadable educational resources and publications.
- Tamil and English content support.
- HTTPS-enabled official school domain.
- Search engine sitemap and robots.txt configuration.

## 4. Repository Structure

| Path | Purpose |
|---|---|
| `index.html` | Homepage |
| `pages/` | Additional institutional pages |
| `css/` | Website stylesheets |
| `js/` | Website functionality and content rendering |
| `images/` | Original website images |
| `audio/` | Audio resources |
| `documents/` | Downloadable documents |
| `public/content/` | CMS-managed JSON content |
| `public/` | Public static assets |
| `scripts/` | Migration and optimization utilities |
| `.pages.yml` | Pages CMS configuration |
| `vite.config.ts` | Vite configuration |
| `package.json` | Dependencies and build commands |
| `dist/` | Generated production output |

## 5. Local Development

### Prerequisites

- Git
- Node.js 22 recommended
- npm
- A code editor such as Visual Studio Code

### Clone the Repository

```bash
git clone https://github.com/kondavil-ramakrishna-maha-vidyalayam/School-website-.git
cd School-website-
```

### Install Dependencies

```bash
npm ci --include=optional
```

### Start the Development Server

```bash
npm run dev
```

Open the local URL displayed in the terminal.

### Create a Production Build

```bash
npm run build
```

### Preview the Production Build

```bash
npm run preview
```

The production build is generated in the `dist/` directory.

## 6. Content Management

Authorized school staff can manage website content through Pages CMS.

**CMS portal:** https://app.pagescms.org/

| Content section | Purpose |
|---|---|
| News | School news and achievements |
| Events | Upcoming and past school events |
| Announcements | Important homepage notices |
| Gallery | Photo albums and photographs |
| Resources | Downloadable PDF documents |

For production updates, authorized staff must select the `main` branch.

Content saved through Pages CMS is committed to GitHub and triggers the Cloudflare Pages deployment workflow.

Staff should refer to the separate CMS Teacher User Guide for detailed operating instructions.

## 7. Deployment

The website is hosted using Cloudflare Pages and connected to the school's GitHub repository.

| Setting | Value |
|---|---|
| Production branch | `main` |
| Testing branch | `cms-integration` |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Production domain | kondavilramakrishnamv.edu.lk |
| Automatic deployment | Enabled |

Changes pushed to the production branch trigger a new deployment. Updates become publicly available after a successful deployment.

## 8. Developer Maintenance Workflow

Before making changes, synchronize the local production branch:

```bash
git switch main
git pull --ff-only origin main
git status
```

This is important because school staff may have published content through Pages CMS.

After making changes:

1. Review the modified files.
2. Test the website locally.
3. Run the production build.
4. Stage only the intended files.
5. Commit with a descriptive message.
6. Push approved production changes.
7. Verify the Cloudflare deployment and live website.

Example:

```bash
git add README.md
git commit -m "Update project documentation"
git push origin main
```

Use the testing branch for significant changes. Review and reconcile branch differences before merging into production.

## 9. Important Maintenance Guidelines

- Do not overwrite `css/style.css` with `public/css/style.css` or vice versa. These files have different contents.
- Do not manually modify generated files in `dist/`.
- Preserve original gallery photographs.
- Gallery thumbnails are generated automatically during production builds.
- Preserve the existing website design unless changes are approved.
- Review `.pages.yml` carefully before modifying CMS fields.
- Maintain regular repository backups.
- Do not force-push to the production branch.
- Do not merge testing content into production without reviewing it.

Refer to the separate Developer Maintenance Guide for detailed technical procedures.

## 10. Security and Privacy

- Use individual authorized accounts for content management.
- Enable two-factor authentication on administrative accounts.
- Never commit passwords, API keys or authentication credentials.
- Do not share account verification links.
- Do not upload confidential student records or sensitive personal information.
- Obtain appropriate approval before publishing student photographs and school information.
- Remember that files committed to a public repository may remain accessible through Git history even after deletion.

## 11. Project Ownership and Administration

This website is maintained for J/ Kondavil Ramakrishna Maha Vidyalayam.

**GitHub organization:**

https://github.com/kondavil-ramakrishna-maha-vidyalayam

**School administration email:**

krmvproject@gmail.com

**Source repository:**

https://github.com/kondavil-ramakrishna-maha-vidyalayam/School-website-

## 12. Developer

**Gamshana Arulkumaran**

Undergraduate — Computer Science and Engineering  
University of Moratuwa, Sri Lanka

Email: gamshana6@gmail.com

GitHub: https://github.com/gamshana15

---

Developed to support the school's digital presence, communication and long-term content management.