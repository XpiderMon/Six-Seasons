<div align="center">

<img src="https://cdn.modrinth.com/data/cached_images/f755c249b8a5a66c75eb47818fb3de5fb8f036d1.png" alt="SixSeasons" width="600">

# 🌦️ SixSeasons

### Bring the six traditional seasons of Bangladesh into Minecraft

**Summer · Monsoon · Autumn · Late Autumn · Winter · Spring**

`Paper 1.20 – 26.3` &nbsp;•&nbsp; `Java 21` &nbsp;•&nbsp; `Paper|Spigot|Purpur|Bukkit`

</div>

---

SixSeasons replaces the endless same-weather world with a living calendar. Each season changes the weather, farming, fishing, breeding, player survival and server events, so what you **wear, grow and build** matters all year round.

<div align="center">
<img src="https://cdn.modrinth.com/data/cached_images/c606b17ab43f4797bcec2d1d33d64a9e3bed8c62.png" alt="A year in six acts" width="800">
</div>

---

## 📅 A Real Calendar

- Progress by **real days** or **Minecraft days**
- Persistent calendar that survives restarts
- Smooth **transition days** between seasons
- Season titles, sounds, **BossBar** and **ActionBar**
- **English by default**, optional Bangla, switchable per player with `/ss lang <en|bn>`

---

## 🌍 The Six Seasons

### ☀️ Summer
<img src="https://cdn.modrinth.com/data/cached_images/4bcac9cae8e06682debb32d9cf82f1506d647645.png" alt="Summer" width="800">

Farmland dries, exposed shallow water slowly evaporates in hot biomes (reversible), multi-day droughts, fruit drop bonuses, heat stress, and **Nor'wester storms**.

### 🌧️ Monsoon
<img src="https://cdn.modrinth.com/data/cached_images/8471cd5faf831aaa4ac035bf261c73b94de2f1cf.png" alt="Monsoon" width="800">

Heavy rain and thunder, faster wheat, sugar cane and bamboo growth, faster fishing bites with bonus loot, mud slowness (avoided on roads), faster boats, and opt-in reversible **river floods**.

### 🌾 Autumn
<img src="https://cdn.modrinth.com/data/cached_images/1a372ec17bc2257c4820f173534524ab96bfddb3.png" alt="Autumn" width="800">

Clear skies, a gentle **Luck** breeze, reversible white reed flower fields on plains and riverbanks, and the **Autumn Festival** (XP boost, fireworks, shop discount hook).

### 🍂 Late Autumn
<img src="https://cdn.modrinth.com/data/cached_images/2a99246a60bbc6da44d3761490f913caf61a9c77.png" alt="Late Autumn" width="800">

Harvest yield bonuses, **Haste** for farmers, golden falling leaves, light morning fog, and a server-wide **Community Harvest Goal**.

### ❄️ Winter
<img src="https://cdn.modrinth.com/data/cached_images/787fb0edd70a1f284559cf7590d81b5704402b5d.png" alt="Winter" width="800">

Dense morning fog, optional surface freezing (off by default), crop slowdown outside heated areas, non-lethal cold hunger drain, faster furnaces and smokers, a craftable **Winter Rice Cake**, and the **Winter Cake Festival**.

### 🌸 Spring
<img src="https://cdn.modrinth.com/data/cached_images/164396267c33b2a638e84e3f165179b818da426b.png" alt="Spring" width="800">

Reversible blooming flowers with a rare-flower chance, faster animal breeding with **twin babies**, **+25% crop growth**, gentle rain, a **Speed** boost, and the **Spring Festival** (particles, XP, Flower Crown).

---

## 🛡️ Armor Protection and Seasonal Effects

Your gear decides how you survive each season. Everything is configurable in `effects.yml`.

<div align="center">
<img src="https://cdn.modrinth.com/data/cached_images/b79b1e19015be521f4b87d177f5d0ba61cebfe49.png" alt="Dress for the season" width="800">
</div>

| Season | What happens |
| --- | --- |
| ☀️ **Summer** | Sun and hot biomes cause heat stress. Iron, Diamond and Netherite armor traps heat; Leather and Turtle gear breathe. Shade and water cool you down. |
| 🌧️ **Monsoon** | Rain makes mud (slowness), avoided on roads or with mud-proof boots. No helmet in a storm soaks you. |
| 🌾 **Autumn** | Clear skies outdoors grant a gentle Luck breeze, with no penalties. |
| 🍂 **Late Autumn** | Hold a hoe or stand near farmland for **Haste**. |
| ❄️ **Winter** | Unprotected players get a frost border, slowness and exhaustion. Insulation per piece: Leather 25, Netherite 20, Diamond 15, Gold 12, Iron 10, Chainmail 8. Roofs and heat sources keep you warm. |
| 🌸 **Spring** | Outdoor daytime **Speed** and festive blossoms. |

---

## 📖 The SixSeason Almanac

<div align="center">
<img src="(https://cdn.modrinth.com/data/cached_images/77cc46021df453d60408b74331da22ca6570b57c.png" alt="Season Almanac GUI" width="800">
</div>

An interactive 45-slot GUI showing the six-season wheel, effects, events and tips.

- Craft it: **Book + Wheat + Sunflower**
- Or run `/sixseason give` or `/sixseason almanac`

---

## 🎉 Events and Festivals

Random seasonal storms and community festivals for Autumn, Winter and Spring, all configurable in `events.yml`, plus the Late Autumn **Community Harvest Goal**.

---

## 🔒 Safe by Design

- Every block change is **tracked and fully reverted**
- Fires a cancellable **`SeasonBlockModifyEvent`**
- Respects **WorldGuard** regions
- Structure-guard radius protects player builds

## ⚡ Built for Performance

- Never scans whole worlds, only chunks near online players
- Capped by `chunks-per-tick` and `blocks-per-tick`
- **Folia supported**

---

## ⌨️ Commands and Permissions

<div align="center">
<img src="(https://cdn.modrinth.com/data/cached_images/d280fa8e69cd3c9e5e968537bd375d66841dcc96.png" alt="Commands and compatibility" width="800">
</div>

| Command | Description | Permission |
| --- | --- | --- |
| `/sixseason` (`/ss`, `/sixseasons`, `/season`) | Current season, day, days left and a tip | `sixseason.use` |
| `/sixseason almanac` | Open the Almanac GUI | `sixseason.almanac` |
| `/sixseason give` | Get the Almanac book | `sixseason.almanac` |
| `/sixseason lang <en\|bn>` | Switch your language | `sixseason.use` |
| `/sixseason set <season>` | Force the active season | `sixseason.admin` |
| `/sixseason skip [days]` | Advance the calendar | `sixseason.admin` |
| `/sixseason event <start\|stop> <event>` | Start or stop an event | `sixseason.admin` |
| `/sixseason reload` | Reload config, messages and recipes | `sixseason.admin` |

---

## 🧩 PlaceholderAPI

| Placeholder | Output |
| --- | --- |
| `%sixseason_season%` | Current season (active language) |
| `%sixseason_season_bn%` | Current season in Bangla |
| `%sixseason_day%` | Day in season |
| `%sixseason_days_left%` | Days remaining |
| `%sixseason_year%` | Calendar year |
| `%sixseason_next_season%` | Next season |
| `%sixseason_event%` | Active event |
| `%sixseason_discount%` | Active shop discount % |

---

## ⚙️ Configuration

| File | Purpose |
| --- | --- |
| `config.yml` | Language, calendar, worlds, display, performance |
| `seasons.yml` | Weather, farming, fishing, breeding and blocks per season |
| `effects.yml` | Armor cold/heat ratings and player effects |
| `events.yml` | Random storms and festivals |
| `messages.yml` | English and Bangla messages (MiniMessage) |

---

## 📥 Installation

1. Download `SixSeasons-1.0.0.jar` into your `plugins/` folder.
2. *(Optional)* Install **PlaceholderAPI** and **WorldGuard**.
3. Start the server once to generate the config files.
4. Run with UTF-8 (`-Dfile.encoding=UTF-8`) so Bangla text renders correctly.

**Requirements:** Paper 1.20 – 26.3 or Folia, Java 21.

---

<div align="center">

**[Source]((https://github.com/XpiderMon/Six-Seasons))** &nbsp;•&nbsp; **[Issues](https://github.com/XpiderMon/Six-Seasons)** &nbsp;•&nbsp; **[Wiki](https://github.com/XpiderMon/Six-Seasons)** &nbsp;•&nbsp; **[Discord](https://discord.gg/Xg6bXfJZMW)**

*Enjoy all six seasons.*

</div>
