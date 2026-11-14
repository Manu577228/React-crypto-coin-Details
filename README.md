<div align="center">

# 🪙 Crypto Coin Details

### Explore cryptocurrency prices, market trends, and detailed coin information in one place.

A responsive cryptocurrency tracker built with **React.js** and powered by the **CoinGecko API**.

[![React](https://img.shields.io/badge/React-17-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CoinGecko](https://img.shields.io/badge/API-CoinGecko-8DC63F?style=for-the-badge)](https://www.coingecko.com/en/api)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](#-contributing)

[Live Demo](#) · [Report a Bug](../../issues) · [Request a Feature](../../issues)

<!-- EDIT: deploy on Vercel or Netlify and replace the # above with your live URL -->

<img src="./Sample-UI-1.PNG" alt="Crypto Coin Details market overview" width="850" />

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [API Integration](#-api-integration)
- [Application Routes](#-application-routes)
- [Troubleshooting](#-troubleshooting)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🔭 Overview

**Crypto Coin Details** is a React-based web app for browsing cryptocurrency market data. It fetches coin information from CoinGecko and shows an overview of the leading cryptocurrencies, with a dedicated page for each coin where you can explore price movements, market statistics, and descriptions.

## ✨ Features

| | Feature | Description |
| --- | --- | --- |
| 🏆 | **Top cryptocurrencies** | Browse the top 50 coins ranked by market capitalization |
| 📊 | **Market overview** | Rank, symbol, current price (USD), 24-hour change, trading volume, and market cap for each coin |
| 🔍 | **Coin detail pages** | Name, logo, rank, and current USD price for a selected coin |
| 📈 | **Price performance** | Percentage change over **1 hour, 24 hours, 7 days, 14 days, 30 days, and 1 year** |
| 🧮 | **Additional statistics** | 24-hour low and high, market cap, and circulating supply |
| 📝 | **Coin descriptions** | Detailed information about each cryptocurrency, sanitized with DOMPurify |
| 📱 | **Responsive layout** | Market-table columns adjust for smaller screens |
| 🧭 | **Client-side navigation** | Instant movement between the coin list and coin pages with React Router |

> **Note:** Market data is requested when the relevant page loads. The app does not currently stream prices continuously.

## 📸 Screenshots

<table>
  <tr>
    <td align="center"><img src="./Sample-UI-1.PNG" alt="Screenshot 1" /></td>
    <td align="center"><img src="./Sample-UI-2.PNG" alt="Screenshot 2" /></td>
  </tr>
  <tr>
    <td align="center"><img src="./Sample-UI-3.PNG" alt="Screenshot 3" /></td>
    <td align="center"><img src="./Sample-UI-4.PNG" alt="Screenshot 4" /></td>
  </tr>
</table>

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| **React.js 17** | Component-based user interface |
| **JavaScript (ES6+)** | Application logic and data rendering |
| **CSS3** | Layout, styling, and responsive design |
| **React Router DOM 6** | Client-side navigation and dynamic coin routes |
| **Axios** | Fetching cryptocurrency data over HTTP |
| **CoinGecko API** | Prices, market data, and descriptions |
| **DOMPurify** | Sanitizing HTML in coin descriptions |
| **React Icons** | Interface icons |
| **Create React App** | Local development and production builds |

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) and npm installed on your machine

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Manu577228/React-crypto-coin-Details.git

# 2. Navigate to the project directory
cd React-crypto-coin-Details

# 3. Install dependencies
npm install

# 4. Start the development server
npm start
```

Then open **http://localhost:3000** in your browser.

### Available Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Runs the app in development mode |
| `npm test` | Launches the Create React App test runner |
| `npm run build` | Creates an optimized production build in `build/` |

## 📂 Project Structure

```text
React-crypto-coin-Details/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── CoinItem.js      # Coin data displayed in each list row
│   │   ├── Coins.js         # Cryptocurrency listing
│   │   ├── Coins.css
│   │   ├── Navbar.js        # Application header
│   │   └── Navbar.css
│   ├── routes/
│   │   ├── Coin.js          # Individual cryptocurrency details
│   │   └── Coin.css
│   ├── App.js               # API request and application routes
│   ├── index.js             # React entry point
│   └── index.css
├── Sample-UI-1.PNG
├── Sample-UI-2.PNG
├── Sample-UI-3.PNG
├── Sample-UI-4.PNG
├── package.json
└── README.md
```

## 🌐 API Integration

The project uses the public [CoinGecko API](https://docs.coingecko.com/) with **Axios** for requests and React hooks to manage the fetched data.

**Market listing** (top 50 by market capitalization):

```http
GET https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=50&page=1&sparkline=false
```

**Individual coin details:**

```http
GET https://api.coingecko.com/api/v3/coins/{coinId}
```

API availability and request limits are governed by CoinGecko.

## 🧭 Application Routes

| Route | Description |
| --- | --- |
| `/` | Cryptocurrency market overview |
| `/coin/:coinId` | Details for a selected cryptocurrency |

## 🩺 Troubleshooting

<details>
<summary><b>Data isn't loading or I see request errors</b></summary>

The free CoinGecko API is rate limited. If you refresh many times in a short period, requests may be rejected (HTTP 429). Wait a minute and try again.

</details>

<details>
<summary><b><code>ERR_OSSL_EVP_UNSUPPORTED</code> when running <code>npm start</code></b></summary>

This can happen when an older Create React App setup runs on newer Node.js versions. Use an older LTS version of Node.js, or run with legacy OpenSSL support:

```bash
# macOS / Linux
NODE_OPTIONS=--openssl-legacy-provider npm start

# Windows (PowerShell)
$env:NODE_OPTIONS="--openssl-legacy-provider"; npm start
```

</details>

<details>
<summary><b>Port 3000 is already in use</b></summary>

Accept the prompt to run on another port, or stop the other process using port 3000.

</details>

## 🗺️ Roadmap

- [ ] Search and filter cryptocurrencies by name or symbol
- [ ] Interactive historical price charts
- [ ] Currency selection and watchlists
- [ ] Loading indicators and friendly API error messages
- [ ] Automatic market data refresh at configurable intervals

Have an idea? [Open an issue](../../issues) and let's discuss it.

## 🤝 Contributing

Contributions, bug reports, and suggestions are welcome.

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/amazing-feature`
3. **Commit** your changes: `git commit -m "Add amazing feature"`
4. **Push** to your fork: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

For major changes, please open an issue first to discuss what you'd like to change.

## 👨‍💻 Author

**Manu Bharadwaj**, Software Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/manu-bharadwaj-3507a345/)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@code-with-Bharadwaj)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Manu577228)

---

<div align="center">

### ⭐ If you find this project useful, please star the repository!

Made with ❤️ using React.js and the CoinGecko API

</div>
