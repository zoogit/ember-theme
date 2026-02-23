# Ember — Element Theme Install Guide

A custom dark theme for our private Matrix space. Warm, intentional, and nothing like Discord.

---

## What You Need

- **Element Web** (browser) — [app.element.io](https://app.element.io) or your invite link
- **Stylus** browser extension — free, one-time install
  - [Chrome / Edge](https://chromewebstore.google.com/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne)
  - [Firefox](https://addons.mozilla.org/en-US/firefox/addon/styl-us/)

---

## Step 1 — Load the Ember Theme JSON

This gives Element the core colors (sidebar, chat background, accents).

1. Open **Element** in your browser
2. Click your **profile picture** (bottom-left) → **All settings**
3. Go to **Appearance**
4. Scroll down to **Custom theme** → click **Add custom theme**
5. Paste in this URL and press Enter:

   ```
   https://raw.githubusercontent.com/zoogit/ember-theme/main/ember-theme.json
   ```

6. The **Ember** theme will appear in your theme list — click it to apply

---

## Step 2 — Apply the CSS Override (Stylus)

This handles everything the theme JSON can't: gradients, fonts, glows, animations, media previews.

### Option A — Import the Stylus File (Easiest)

1. Install Stylus from the link above
2. Click the Stylus icon in your browser toolbar → **Manage**
3. Click **Import** → select the file `ember-stylus-export.json` (pinned in #welcome)
4. Done — reload Element

### Option B — Paste Manually

1. Install Stylus
2. Click the Stylus icon → **Write new style**
3. Copy the entire contents of `ember-override.css`
4. Paste into the code box
5. Under **Applies to**, set it to: **URLs on the domain** → `app.element.io`
   *(or your server URL if self-hosted)*
6. Click **Save** — reload Element

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Colors apply but fonts don't load | Make sure Stylus is active and the style is enabled (toggle in popup) |
| Theme resets after update | Re-select Ember in Appearance settings after Element updates |
| CSS doesn't apply | Check that the Stylus domain matches your Element URL exactly |
| Some panels look wrong | Hard refresh: `Ctrl+Shift+R` / `Cmd+Shift+R` |

---

## For the Self-Hosted Future

When we move to our own Synapse server, the theme JSON and CSS slot in via `config.json` — no Stylus needed. The files won't change, just the delivery method.

---

*Built for the Ember community. Questions → #welcome.*
