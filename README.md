<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Service Connect: cards slide in for a provider, the provider filters and the request wizard.">
  </picture>
</p>

ServiceConnect is a front-end prototype of a service marketplace. Visitors browse provider categories, filter providers by industry and rating, open a provider's details and fill in a request in a step-by-step form. A separate view shows platform analytics with charts. It is plain HTML, CSS and JavaScript with no build step and no backend.

![HTML](https://img.shields.io/badge/HTML5-351E2B?logo=html5&logoColor=5EEAD4)
![CSS](https://img.shields.io/badge/CSS3-351E2B?logo=css3&logoColor=5EEAD4)
![JavaScript](https://img.shields.io/badge/JavaScript-351E2B?logo=javascript&logoColor=FFC857)
![Chart.js](https://img.shields.io/badge/Chart.js-351E2B?logo=chartdotjs&logoColor=FFC857)

## What is on the page

| Section | What it does |
|---|---|
| Home | Hero with a search box |
| Services | Featured service categories that filter the provider list |
| Providers | Provider cards with industry and rating filters, and a details modal |
| Request | A three-step request form with a progress bar and a success message |
| Progress (`#admin`) | Platform totals and two Chart.js charts |

The data is a JavaScript object in `app.js`: five sample providers (TechNova Solutions, Creative Design Studio, Digital Marketing Pros, Thompson & Associates, Green Valley Restaurant) across five industries, plus the analytics numbers. Nothing is saved when you submit the form. Images use `via.placeholder.com` URLs.

```mermaid
flowchart LR
    D["appData in app.js<br/>5 providers, analytics"] --> R["Render functions"]
    R --> UI["index.html sections"]
    UI -->|"search, category, industry, rating"| F["Filter handlers"]
    F --> R
    UI -->|"Request wizard"| W["3 steps, validation, success modal"]
    D --> C["Chart.js charts"]
```

## Run it

```bash
git clone https://github.com/Nayeemshaik29/CodegnanConnect.git
cd CodegnanConnect
npx serve .        # or open index.html in a browser
```

Chart.js and Font Awesome load from CDNs, so you need an internet connection.

## Project structure

```
index.html   page markup (464 lines)
app.js       sample data, rendering, filters, wizard and charts (1,447 lines)
style.css    styles (1,645 lines)
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
