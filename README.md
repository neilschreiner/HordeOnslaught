# Horde Onslaught

A free, ad-free lane-runner shooter built as a single self-contained HTML5 Canvas page for GitHub Pages.

## Features

* **4 Selectable Areas (each with 3 enemy strength tiers):**

  * **Stone Bridge (Medieval):** Foot Soldiers, Horse Knights, and Catapults + Orc Warlord boss.

  * **Jungle Path:** Spiders, Snakes, and Monkeys + Alpha Kong boss.

  * **City Street (Zombies):** Walkers, Runners, and Brute Zombies + Mech Brute boss.

  * **Christmas:** Play as **Santa** with **Reindeer** troops (Rudolph included!) against Mini Snowmen, Frosty Guards, and Icicle Snowmen + the **Ghoul Snowman** boss, falling snow, and Gift Box bonuses.

* **Classic 3-Lane Risk/Reward Loop:** Fast-paced left `+1` gates, continuous center enemy stream (every enemy slipping past deducts 1 troop), and slower right bonus barrels/crates/gift boxes (`+15` to `+33`).

* **Fast Formation Power-Up Tiles:** Catch zipping `LINE` (wide spread), `COLUMN` (+25% focused damage), or `DELTA` (+18% fire rate) tiles for 10-second tactical buffs.

* **2 Modes:** Unlimited **Boss Stages** (+28% scaling per stage) and **Endless Wave**.

* **Free Local Upgrades:** Spend earned coins on Start Squad, Fire Rate, and Damage (saved locally in `localStorage`).

* **Mobile & Desktop Controls:** Touch/mouse drag left & right, or `A`/`D` and Arrow keys. Auto-fire is always on.

## Hosting on GitHub Pages

1. Create a new public repository on GitHub.

2. Click **Add file → Upload files** and drag in `index.html`, `manifest.json`, and `README.md`.

3. Commit the changes.

4. Go to **Settings → Pages**, set **Source** to **Deploy from a branch**, pick `main` / `/ (root)`, and click **Save**.

5. Your game will be live at `https://<your-username>.github.io/<repo-name>/`.