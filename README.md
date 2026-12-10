# Md. Rifat Chowdhury: portfolio

A plain HTML and CSS website. No build step and nothing to install.

```
rifat-portfolio/
├── index.html            ← all the page content (text, links, sections)
├── assets/css/style.css  ← theme colours and a few global styles
└── assets/images/        ← your photo, the Technova photo, certificates
```

## See it on your computer

Double-click `index.html`. It opens in your browser.

## Edit it

Open the folder in VS Code.

- **Text:** find the words in `index.html` and change them. Each part of the page starts with a comment, such as `<!-- ===== HERO ===== -->` or `<!-- ===== CONTACT ===== -->`.
- **Colours:** change the variables at the top of `assets/css/style.css`. For example, `--accent: #D4F06A;` is the lime colour used everywhere.
- **Photo:** replace `assets/images/rifat.jpg` with a new photo of the same name.
- **New certificate:** put the image in `assets/images/`, then copy one `<article>` card in the LEADERSHIP & CERTIFICATES part of `index.html` and change its image path and text.
- **New project:** copy the EduSmart BD `<article>` in the PROJECTS part and edit it.

Save the file and refresh the browser to see your change.

## Put it online (free)

### GitHub + Vercel (recommended)

**1. Put the code on GitHub**

1. Go to github.com → **New repository** → name it `portfolio` → Public → **Create repository**.
2. On the new repo page click **uploading an existing file**.
3. Unzip `rifat-portfolio.zip`, open the `rifat-portfolio` folder, select everything inside it
   (index.html, README.md, assets) and drag it onto the page. Then **Commit changes**.
   `index.html` must be at the top of the repo, not inside another folder.

**2. Deploy on Vercel**

1. Go to vercel.com → **Sign up / Log in with GitHub**.
2. **Add New… → Project** → find your `portfolio` repo → **Import**.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. Click **Deploy**. About 30 seconds later you get a link like `https://portfolio-xxxx.vercel.app`.
5. For a nicer link: Project → **Settings → Domains** → edit the vercel.app name, for example
   `rifat-chowdhury.vercel.app`, if it's free.

**3. Update it later**

Edit the files on GitHub (pencil icon) or push from VS Code. Vercel redeploys by itself
every time the repo changes.

### Other option: Cloudflare Pages

From the terminal, inside this folder:

```
npx wrangler pages deploy . --project-name=rifat-chowdhury
```

The first time, it asks you to log in and to create the project. Your site will be at
`https://rifat-chowdhury.pages.dev`. Run the same command again after every edit.

Or without the terminal: Cloudflare dashboard → Workers & Pages → Create → Pages →
upload your files → choose this folder → Deploy.

### Your own domain (optional)

Buy a domain like `rifatchowdhury.me`, then add it in Vercel under Settings → Domains.
