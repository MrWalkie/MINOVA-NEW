# Minova website

A static site for minovamc.net: `index.html` plus the `assets/` folder. No build step.

## Things to edit

Open `index.html`, scroll to the `<script>` near the bottom, and change the block marked "Edit these":

- `DISCORD_URL`: paste your Discord invite link. The button switches from "Discord coming soon" to "Join our Discord".
- `STORE_URL`: already set to https://store.minovamc.net for the Tebex store.
- `RANKS`: rank names, the short perk line, and the color for each. The perks shown now are placeholders.

The Survival, Lobby and Rules text is plain HTML higher up in the same file.

The live player count comes from the free mcsrvstat.us API. It caches results for a few minutes, so the count can lag a little.

## Hosting on GitHub Pages (free)

1. On github.com, create a new **public** repository, for example `minova-website`.
2. Click "uploading an existing file" and drag in `index.html`, `README.md`, `CNAME` and the `assets` folder. Commit.
3. In the repo, open Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. In the same Pages screen, type `minovamc.net` under Custom domain and save. (The `CNAME` file already says this.)
5. Add the DNS records below at your domain registrar.
6. Once the DNS check turns green (minutes to a few hours), tick "Enforce HTTPS".

## DNS records for minovamc.net

Keep your existing `play` record exactly as it is. Only the bare domain (`@`) and `www` change.

If there is an A record for `@` that points at the Minecraft proxy's IP, delete it first.

| Type  | Name | Value                |
|-------|------|----------------------|
| A     | @    | 185.199.108.153      |
| A     | @    | 185.199.109.153      |
| A     | @    | 185.199.110.153      |
| A     | @    | 185.199.111.153      |
| AAAA  | @    | 2606:50c0:8000::153  |
| AAAA  | @    | 2606:50c0:8001::153  |
| AAAA  | @    | 2606:50c0:8002::153  |
| AAAA  | @    | 2606:50c0:8003::153  |
| CNAME | www  | mrwalkie.github.io   |
| A     | play | (unchanged: your proxy's IP) |

The AAAA records are optional but recommended.

Note: after this, typing just `minovamc.net` in Minecraft will no longer reach the server. Players should use `play.minovamc.net`. If you want the bare domain to work in Minecraft too, add an SRV record: name `_minecraft._tcp`, priority 0, weight 5, port 25565 (or your proxy's port), target `play.minovamc.net`.
