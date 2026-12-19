# AxloMC Website

The official website for **AxloMC**, an upcoming Java Edition Minecraft server (1.21+) with three gamemodes: Survival SMP, Factions and Minigames. Owner and developer: **Heowoiblerie**.

Server address: `play.axlomc.net`

This is a plain static website: one HTML file, no frameworks, no build tools, no dependencies to install. It works on GitHub Pages for free.

---

## Table of contents

1. [What's in this project](#1-whats-in-this-project)
2. [What the website contains](#2-what-the-website-contains)
3. [Preview the site on your computer](#3-preview-the-site-on-your-computer)
4. [Upload to GitHub (step by step)](#4-upload-to-github-step-by-step)
5. [Publish with GitHub Pages](#5-publish-with-github-pages)
6. [Editing the site](#6-editing-the-site)
7. [Changing the look (colors and fonts)](#7-changing-the-look-colors-and-fonts)
8. [Using your own domain](#8-using-your-own-domain)
9. [How the live server status works](#9-how-the-live-server-status-works)
10. [Updating the site later](#10-updating-the-site-later)
11. [Troubleshooting](#11-troubleshooting)
12. [Things still to fill in](#12-things-still-to-fill-in)
13. [Credits and legal](#13-credits-and-legal)

---

## 1. What's in this project

```
axlomc-website/
├── index.html    The entire website (HTML + CSS + JavaScript in one file)
└── README.md     This guide
```

- **`index.html`** is the only file the website needs. Everything (layout, styling, scripts) is inside it.
- **`README.md`** is just documentation. GitHub shows it on the repository's front page. It is not part of the website itself, and you can delete it if you want.

Two things load from the internet when someone visits the site:
- **Google Fonts** (the pixel-style heading font and the body font).
- **mc-heads.net** (the owner's Minecraft skin head picture).
- **api.mcsrvstat.us** (the live server status check, see section 9).

If any of these are unavailable, the site still works. The fonts fall back to system fonts, the skin picture hides itself, and the status line shows "Status unavailable right now".

---

## 2. What the website contains

From top to bottom:

| Section | What it shows |
|---|---|
| **Navigation bar** | Logo, links to Gamemodes / Features / Owner, and a clickable server address that copies the IP. Sticks to the top while scrolling. |
| **Hero** | "Launching soon · Season 1" badge, the AxloMC title, the tagline, an "Explore gamemodes" button, a copy-IP button and a live server status line. |
| **Gamemodes** | "Three worlds, three reasons to stay": cards for Survival SMP, Factions and Minigames. |
| **Who it's for** | Three cards: casual players, builders and creators, Minecraft newcomers. |
| **Why AxloMC** | Six feature cards: hand-built gamemodes, no pay-to-win, player economy, uptime, weekly events, staff who play. |
| **The owner** | "Made by Heowoiblerie", the owner's Minecraft skin head and a short bio. |
| **Stats** | 3 gamemodes, 24/7 uptime target, 0 pay-to-win, plus a quote from the owner. |
| **Footer** | Explore links, "Before launch" info, copyright and the Mojang/Microsoft non-affiliation notice. |

Other built-in behavior:
- **Responsive**: works on phones, tablets and desktops.
- **Copy-IP buttons**: click the address in the nav bar or the hero button to copy `play.axlomc.net`. A small "IP copied!" message pops up.
- **Smooth scrolling** when you click the navigation links.
- **Automatic year** in the footer copyright.

---

## 3. Preview the site on your computer

You don't need to install anything.

1. Download `index.html` to a folder.
2. Double-click it. It opens in your web browser.

That's the whole site. Any edit you save in `index.html` shows up when you refresh the browser tab.

Note: the live status check may show "Status unavailable" when opened straight from your computer in some browsers. It works normally once the site is on GitHub Pages.

---

## 4. Upload to GitHub (step by step)

### Option A: Using the GitHub website (easiest, no software needed)

1. Go to <https://github.com> and sign in (or create a free account).
2. Click the **+** icon in the top-right corner, then **New repository**.
3. Fill in the form:
   - **Repository name**: `axlomc-website` (any name works, but remember it, because it becomes part of the website address).
   - **Public**: leave it on Public. GitHub Pages is free for public repositories.
   - You can leave the other options unticked. Do not tick "Add a README", because you are uploading your own.
4. Click **Create repository**.
5. On the new empty repository page, click the **uploading an existing file** link (or **Add file > Upload files**).
6. Drag `index.html` and `README.md` into the upload area. Both files must be in the **root** of the repository, not inside a folder.
7. Scroll down, leave the commit message as it is (or write "Add AxloMC website"), and click **Commit changes**.

Your files are now on GitHub. Continue to section 5 to make the website live.

### Option B: Using git on the command line

If you have git installed:

```bash
cd path/to/your/axlomc-folder
git init
git add index.html README.md
git commit -m "Add AxloMC website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/axlomc-website.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. Create the empty repository on GitHub first (steps 1 to 4 above).

---

## 5. Publish with GitHub Pages

1. Open your repository on GitHub.
2. Click the **Settings** tab (top row of the repository page).
3. In the left sidebar, click **Pages**.
4. Under **Build and deployment**, find **Source** and choose **Deploy from a branch**.
5. Under **Branch**, choose **main** and, in the folder dropdown next to it, **/ (root)**. Click **Save**.
6. Wait 1 to 2 minutes. Refresh the Pages settings page. A box appears at the top saying **Your site is live at ...**.

Your website address will be:

```
https://YOUR-USERNAME.github.io/axlomc-website/
```

(Replace `YOUR-USERNAME` with your GitHub username and `axlomc-website` with your repository name.)

**Tip:** If you name the repository exactly `YOUR-USERNAME.github.io`, the site goes to the shorter address `https://YOUR-USERNAME.github.io/` with no folder name at the end.

You can check progress under the **Actions** tab. A "pages build and deployment" job with a green tick means it's live.

---

## 6. Editing the site

Everything is in `index.html`. Open it in any text editor (Notepad, VS Code, TextEdit in plain-text mode). The file has three parts:

1. **`<style>`** near the top: all the colors, spacing and layout.
2. **The page content** in the middle: the text and sections you see on the site.
3. **`<script>`** at the bottom: the copy-IP button and the live status check.

You can also edit directly on GitHub: open the file in your repository, click the **pencil icon**, make changes, and click **Commit changes**. The live site updates within a minute or two.

### Change the server IP

The address appears in a few places. Search the file for `play.axlomc.net` and replace every match. The important one is in the script near the bottom:

```js
const CONFIG = { ip: "play.axlomc.net" };
```

This value is used for the copy button and the live status check. The visible text in the nav bar, hero button and footer text should be changed to match as well.

### Change gamemode, audience and feature cards

Each card looks like this:

```html
<div class="card"><div class="ic">&#127757;</div><h3>Survival SMP</h3><p>A long-term world with land claiming and player trade.</p></div>
```

- `<div class="ic">...</div>` is the emoji icon. Replace it with any emoji, or delete the whole `ic` div to remove the icon.
- `<h3>...</h3>` is the card title.
- `<p>...</p>` is the description.

To **add a card**, copy a whole `<div class="card">...</div>` line and paste it next to the others. The grid adjusts automatically. To **remove a card**, delete its line.

### Change the owner section

Find the `<section class="alt" id="about">` block. The owner name, role and bio are inside it:

```html
<h3>Heowoiblerie</h3>
<span class="role">Owner &amp; Developer</span>
<p>Developer, plugin writer and map builder behind AxloMC. ...</p>
```

The skin head picture is loaded from `https://mc-heads.net/avatar/Heowoiblerie/96`. If the owner's Minecraft username is different from the website name, change `Heowoiblerie` in that link to the exact in-game username.

### Change the stats and the quote

In the Stats section, each stat looks like `<div class="stat"><b>3</b><span>Gamemodes</span></div>`. The big number is inside `<b>` and the label inside `<span>`.

The quote is the `<blockquote>` block. Replace the placeholder text with the real quote and keep the `<cite>` name line.

### Add a Discord button

There is no Discord link yet because the community Discord opens at launch. When you have an invite link:

1. In the hero section, find the line with `<div class="btns">`.
2. Add this button next to the existing ones:

```html
<a class="btn" href="https://discord.gg/YOUR-INVITE" target="_blank" rel="noopener">Join our Discord</a>
```

3. Optionally add a link in the footer's "Before launch" column and update its text.

### Change the "Launching soon" badge

Search for `Launching soon` in the file. When the server opens, change it to something like `Season 1 is live`. (The script also switches the badge to "Server online" automatically when it detects the server is up.)

### Add or remove navigation links

The nav links are the `<li>` items inside `<nav>`. Each link points to a section's `id`. For example `href="#features"` jumps to `<section id="features">`. To add a new section, give it an `id` and add a matching link.

---

## 7. Changing the look (colors and fonts)

### Colors

All colors are defined once at the top of the `<style>` block:

```css
:root{
  --bg:#0f1226;     /* page background */
  --bg2:#171a38;    /* alternate section background */
  --card:#1d2147;   /* card background */
  --line:#2d3270;   /* borders */
  --pink:#ff8fc7;   /* headings and highlights */
  --pink2:#ff5fae;  /* buttons and number badges */
  --aqua:#6ee7f2;   /* accent color */
  --text:#eef0ff;   /* main text */
  --muted:#a9aed6;  /* softer text */
}
```

Change a hex value and the whole site updates. Use a color picker site (search "hex color picker") to find values.

### Fonts

The site uses two Google Fonts, loaded by the `<link href="https://fonts.googleapis.com/css2?...">` line in the `<head>`:

- **Press Start 2P**: pixel-style headings.
- **Nunito**: body text.

To switch fonts, pick new ones on <https://fonts.google.com>, replace the `<link>` line with the one Google gives you, and update the `font-family` rules in the CSS (the `body` rule and the `h1,h2,h3` rule).

---

## 8. Using your own domain

Once the site works on `github.io`, you can use a custom domain such as `www.axlomc.net`. You need to own the domain.

### Step 1: Tell GitHub

1. Repository **Settings > Pages**.
2. Under **Custom domain**, type your domain (for example `www.axlomc.net`) and click **Save**.
3. GitHub creates a file named `CNAME` in your repository. This is normal. Don't delete it.

### Step 2: Set DNS records at your domain provider

**For a `www` subdomain (recommended):** add a **CNAME** record:

| Type | Name/Host | Value |
|---|---|---|
| CNAME | `www` | `YOUR-USERNAME.github.io` |

**For the bare domain (`axlomc.net` with no `www`):** add four **A** records:

| Type | Name/Host | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

Check GitHub's current instructions at <https://docs.github.com/pages> in case these addresses have changed.

### Step 3: Turn on HTTPS

DNS changes can take from a few minutes up to 24 hours. When GitHub finishes checking, go back to **Settings > Pages** and tick **Enforce HTTPS**.

### Important: don't mix up the website and the game server

If `play.axlomc.net` is the **game server** address, point that name at your Minecraft server host, not at GitHub. Use a different name for the website (for example `www.axlomc.net` or `axlomc.net`). Your Minecraft host will tell you what records to create for the game address.

---

## 9. How the live server status works

The line under the hero buttons ("Online: 5 / 100 players" or "Not open yet, launching soon") is filled in by a short script in `index.html`. When someone opens the page, it asks the free public service **mcsrvstat.us** (`api.mcsrvstat.us`) whether `play.axlomc.net` is online, and then refreshes the answer every 5 minutes.

- **Server not running or not set up yet**: shows "Not open yet, launching soon" with an amber dot.
- **Server online**: shows a green dot, the current player count, and changes the badge to "Server online".
- **Service unreachable**: shows "Status unavailable right now".

If you ever want to remove it, delete the line `<div class="status">...</div>` in the hero and the `status()` function in the script.

Note that this relies on a third-party service. Their usage rules and uptime are outside your control. Their website is <https://mcsrvstat.us>.

---

## 10. Updating the site later

**On the GitHub website:**
1. Open `index.html` in your repository.
2. Click the pencil icon, make your edits.
3. Click **Commit changes**. The live site refreshes in 1 to 2 minutes.

**With git:**
```bash
git add index.html
git commit -m "Update site"
git push
```

If you don't see changes straight away, do a hard refresh in your browser (Ctrl+Shift+R on Windows/Linux, Cmd+Shift+R on Mac). Browsers cache pages.

---

## 11. Troubleshooting

**"404 There isn't a GitHub Pages site here"**
- Make sure `index.html` is in the root of the repository (not inside a folder) and is spelled exactly `index.html` in lowercase.
- Check Settings > Pages is set to **main** and **/ (root)**.
- Wait a couple of minutes and refresh.

**The Pages option says it's unavailable**
- Free accounts need the repository to be **Public** for GitHub Pages.

**The page shows no styling or plain fonts**
- The Google Fonts link may be blocked (for example by a school or work network). The layout and colors will still work, with different fonts.

**The server status always says "unavailable"**
- Some browser extensions and networks block third-party requests. Try another browser or network.
- If your server address changed, update `ip` in the `CONFIG` line.

**The skin head picture is missing**
- The username in the `mc-heads.net` link must match an existing Minecraft account. If it's wrong or the service is down, the picture hides itself and the rest of the page is unaffected.

**My custom domain isn't working**
- DNS changes can take up to 24 hours.
- Check that you didn't point the game-server name at GitHub (see the note in section 8).
- Make sure the `CNAME` file GitHub created is still in your repository.

**I broke something while editing**
- On GitHub, open `index.html`, click **History**, find an earlier version, and use **...  > View file** to copy the old code back.

---

## 12. Things still to fill in

These parts of the site are placeholders and should be replaced with your real content:

- [ ] **Owner bio**: currently a short generic line.
- [ ] **Quote**: currently says to add your quote.
- [ ] **Card descriptions** in "Who it's for" and "Why AxloMC": written as a starting point.
- [ ] **Discord invite**: add the button once the Discord opens (see section 6).
- [ ] **"Launching soon" badge and footer text**: update when the server opens.
- [ ] **Colors and fonts**: set to a pink and aqua theme to start. Change them to match your branding (section 7).

---

## 13. Credits and legal

- Website built for AxloMC. Owner and developer: Heowoiblerie.
- Fonts: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) and [Nunito](https://fonts.google.com/specimen/Nunito) from Google Fonts (open font licenses).
- Skin images: [mc-heads.net](https://mc-heads.net).
- Server status: [mcsrvstat.us](https://mcsrvstat.us).
- **AxloMC is not affiliated with or endorsed by Mojang Studios or Microsoft.** Minecraft is a trademark of Mojang AB. This notice is included in the website footer and should stay there.
