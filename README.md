# ZoD GamerZ website

## 1. Publish the website on GitHub Pages (free)
1. Create a new GitHub repository (example: `zod-gamerz`).
2. Upload everything in this folder (`index.html`, `.nojekyll`, `README.md`, `status-service/`).
3. Repository **Settings > Pages > Build and deployment**: Source = **Deploy from a branch**, Branch = **main**, folder = **/ (root)**. Save.
4. After about a minute your site is live at `https://YOUR-NAME.github.io/zod-gamerz/`.

## 2. First login
Register with the username `jaikutty`. That account becomes **Owner** and is the only one that sees **Admin > Site**.
Then open **Admin > Site** to set your logo, Discord link and status API.
Default server: `217.156.22.182:27015` (change it in Admin > Servers).

## 3. Live player counts (optional)
Browsers cannot query CS 1.6 servers, so run the small service in `status-service/` on any host (VPS, Render, Railway):

    cd status-service
    npm install
    ALLOWED=217.156.22.182:27015 npm start

Paste `https://YOUR-HOST/status` into **Admin > Site > Live status API URL**.

## Important: what this version is
This is a front-end version. Accounts, chat, pings, tickets and applications are stored in each visitor's own browser, so:
- other players do not see your chat, tickets or applications
- verification and password-reset codes are shown on screen, no email is sent
- admin rights are checked only in the browser

For a real public community you need a backend (Supabase or Firebase) for accounts, email codes, and shared chat/tickets/applications.
