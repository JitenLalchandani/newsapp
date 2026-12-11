# 📰 NewsMonkey

React news reader with live top headlines from [NewsAPI](https://newsapi.org).

## Features
- 7 categories: General, Business, Entertainment, Health, Science, Sports, Technology
- Infinite scroll and a top loading bar
- React Router v6 routing, with reusable `News`, `NewsItem`, `Navbar` and `Spinner` components

## Tech Stack
React 19 · React Router 6 · Create React App · NewsAPI

## Setup
```bash
git clone https://github.com/JitenLalchandani/newsapp.git
cd newsapp && npm install
```
Create `.env` in the project root:
```env
REACT_APP_NEWS_API_KEY=your_newsapi_key
```
Then:
```bash
npm start        # http://localhost:3000
npm run build    # production build → build/
```

## Project Structure
```
src/
├── App.js              # routes, one per category
└── components/
    ├── News.js         # fetch + infinite scroll
    ├── NewsItem.js     # article card
    ├── navbar.js
    └── Spinner.js
```

## Note
NewsAPI's free plan only works from `localhost`. A deployed build needs a paid plan or a server-side proxy that keeps the key off the client.
