# MovieApp

A React movie search app that queries the OMDb API and shows details for each title.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![License: MIT](https://img.shields.io/badge/License-MIT-7F5AF0?style=flat-square)

**Live demo:** https://muneeb759.github.io/MovieApp/

## Features

- Search movies by title
- Results grid with a detail page per movie (`SingleMovie`)
- Shared state through React Context (`context.js`)
- Routing with React Router and an error page

## Project structure

```
src/
  App.js
  context.js
  Home.js
  Search.js
  Movies.js
  SingleMovie.js
  Error.js
```

## Run locally

```bash
git clone https://github.com/Muneeb759/MovieApp.git
cd MovieApp
npm install
npm start
```

The app runs at http://localhost:3000.

> You need an [OMDb API key](https://www.omdbapi.com/apikey.aspx) for searches to work.

## Author

**Muhammad Muneeb** · [Portfolio](https://m-muneeb.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/muhammad-muneeb19/) · [GitHub](https://github.com/Muneeb759)

## License

Released under the [MIT License](LICENSE).
