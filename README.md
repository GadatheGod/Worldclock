<div align="center">
<img src="assets/banner.svg" alt="World Clock — three timezone clocks with ticking second hands" width="100%"/>
</div>

# 🕐 World Clock

A beautiful, real-time world clock web application displaying live analog and digital clocks for cities across the globe.

![World Clock](https://github.com/GadatheGod/Worldclock/blob/main/screenshot.png)

## ✨ Features

- **100+ Cities** — Covers major cities across all continents
- **Analog + Digital** — Each city shows both a live analog clock face and digital time
- **Day/Night Indicator** — Sun ☀️ or moon 🌙 icon based on local hours (6 AM – 6 PM)
- **DST-Aware** — Automatic daylight saving time support via the browser's `Intl` API
- **Continent Grouping** — Cities organized by continent with color-coded labels
- **Live Search** — Filter cities instantly by name or country
- **UTC Reference** — Header displays current UTC date and time
- **Responsive Design** — Works on desktop, tablet, and mobile
- **Zero Dependencies** — Pure HTML, CSS, and vanilla JavaScript

## 🚀 Usage

Simply open `index.html` in any modern web browser. No build step, no server required.

```bash
# Open directly in your browser
open index.html       # macOS
start index.html      # Windows
xdg-open index.html   # Linux
```

Or deploy to any static hosting:
- [GitHub Pages](https://pages.github.com/)
- [Netlify](https://netlify.com)
- [Vercel](https://vercel.com)

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, grid, animations) |
| Logic | Vanilla JavaScript (ES6+) |
| Fonts | Inter + JetBrains Mono (Google Fonts) |
| Timezone Data | Browser `Intl.DateTimeFormat` API |

## 📁 Project Structure

```
Worldclock/
├── index.html    # Main application (HTML + embedded CSS/JS)
├── cities.js     # City data with timezone and flag emoji
├── README.md     # This file
└── LICENSE       # MIT License
```

## 🌍 Cities Covered

The app includes **100+ cities** across:

- **North America** — New York, Los Angeles, Chicago, Toronto, Vancouver, and more
- **Central America** — Mexico City, Guatemala City, San Salvador
- **South America** — São Paulo, Buenos Aires, Bogotá, Lima, Santiago
- **Europe** — London, Paris, Berlin, Rome, Madrid, Moscow, and more
- **Africa** — Cairo, Lagos, Nairobi, Johannesburg, Casablanca
- **Asia** — Tokyo, Shanghai, Mumbai, Singapore, Seoul, Bangkok, Dubai
- **Oceania** — Sydney, Melbourne, Auckland, Perth

## 🎨 Customization

Want to add your own city? Edit `cities.js`:

```javascript
{ name: "Your City", country: "Country Name", tz: "Timezone/Name", flag: "🏳️" }
```

Find timezone names at [timezonedb.com](https://timezonedb.com/time-zones) or the [IANA TZ database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

## 📝 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## ⭐ Show Your Support

If you find this project useful, give it a star on GitHub!
