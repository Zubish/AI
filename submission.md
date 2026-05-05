# Pricing Card Fix and Refactor

## AI Prompt Used

```text
Identify and fix the layout and HTML/CSS bugs in this pricing card snippet. Then refactor it into a reusable card component that accepts a title, price, features, and button text. Make the layout responsive, make the button visibly interactive and functional, and return clean HTML, CSS, and JavaScript in one testable file.
```

## Before Code

```html
<!DOCTYPE html>
<html>
<head>
<style>
.pricing {
width: 300px;
margin: auto;
background-color: #fff;
box-shdow: 0 0 10px #ccc;
padding: 10px;
text-align: left;
}

.title {
font-size: 22px;
font-weight: bold;
}

.price {
font-size: 18px;
color: green;
}

.features {
list-style: none;
padding-left: 0;
}

.features li {
padding: 4px;
border-bottom: 1px solid #eee;
}

.btn {
background: blue;
color: white;
padding: 10px 20px;
border: none;
margin-top: 10px;
}

.btn:hover {
background: darkblue;
}
</style>
</head>
<body>

<div class="pricing">
<h2 class="title">Basic Plan<h2>
<p class="price">$9.99 /month</p>

<ul class="features">
<li>1 GB Storage</li>
<li>Basic Support</li>
<li>All Core Features</li>
</ul>

<button class="btn">Start Trial</button>
</div>

</body>
</html>
```

## Fixed and Refactored Code

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Reusable Pricing Card</title>
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      padding: 24px;
      font-family: Arial, sans-serif;
      background: #f4f7fb;
      color: #172033;
    }

    .pricing-grid {
      width: min(100%, 980px);
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 20px;
    }

    .pricing-card {
      display: flex;
      flex-direction: column;
      gap: 16px;
      min-height: 100%;
      padding: 24px;
      background-color: #fff;
      border: 1px solid #e4e8f0;
      border-radius: 8px;
      box-shadow: 0 10px 28px rgba(31, 45, 61, 0.12);
      text-align: left;
    }

    .pricing-card__title {
      margin: 0;
      font-size: 1.4rem;
      font-weight: 700;
    }

    .pricing-card__price {
      margin: 0;
      font-size: 1.2rem;
      font-weight: 700;
      color: #137a45;
    }

    .pricing-card__features {
      flex: 1;
      list-style: none;
      margin: 0;
      padding: 0;
    }

    .pricing-card__features li {
      padding: 10px 0;
      border-bottom: 1px solid #edf0f5;
    }

    .pricing-card__features li:last-child {
      border-bottom: none;
    }

    .pricing-card__button {
      width: 100%;
      border: none;
      border-radius: 6px;
      margin-top: auto;
      padding: 12px 18px;
      background: #1457d9;
      color: #fff;
      font: inherit;
      font-weight: 700;
      cursor: pointer;
      transition: background 160ms ease, transform 160ms ease;
    }

    .pricing-card__button:hover,
    .pricing-card__button:focus-visible {
      background: #0f3f9e;
    }

    .pricing-card__button:focus-visible {
      outline: 3px solid #9fc0ff;
      outline-offset: 2px;
    }

    .pricing-card__button:active {
      transform: translateY(1px);
    }

    .status {
      width: min(100%, 980px);
      min-height: 24px;
      margin: 18px auto 0;
      color: #3d4a5c;
      text-align: center;
    }
  </style>
</head>
<body>
  <main>
    <section class="pricing-grid" id="pricingGrid" aria-label="Pricing plans"></section>
    <p class="status" id="status" role="status" aria-live="polite"></p>
  </main>

  <script>
    const plans = [
      {
        title: "Basic Plan",
        price: "$9.99 / month",
        features: ["1 GB Storage", "Basic Support", "All Core Features"],
        buttonText: "Start Trial"
      },
      {
        title: "Pro Plan",
        price: "$19.99 / month",
        features: ["10 GB Storage", "Priority Support", "Advanced Features"],
        buttonText: "Choose Pro"
      },
      {
        title: "Team Plan",
        price: "$49.99 / month",
        features: ["50 GB Storage", "Team Support", "Admin Controls"],
        buttonText: "Choose Team"
      }
    ];

    function createPricingCard({ title, price, features, buttonText }) {
      const card = document.createElement("article");
      card.className = "pricing-card";

      const heading = document.createElement("h2");
      heading.className = "pricing-card__title";
      heading.textContent = title;

      const priceElement = document.createElement("p");
      priceElement.className = "pricing-card__price";
      priceElement.textContent = price;

      const featureList = document.createElement("ul");
      featureList.className = "pricing-card__features";

      features.forEach((feature) => {
        const item = document.createElement("li");
        item.textContent = feature;
        featureList.appendChild(item);
      });

      const button = document.createElement("button");
      button.className = "pricing-card__button";
      button.type = "button";
      button.textContent = buttonText;
      button.addEventListener("click", () => {
        document.getElementById("status").textContent = `Selected: ${title}`;
      });

      card.append(heading, priceElement, featureList, button);
      return card;
    }

    const pricingGrid = document.getElementById("pricingGrid");
    plans.forEach((plan) => {
      pricingGrid.appendChild(createPricingCard(plan));
    });
  </script>
</body>
</html>
```

## What Was Fixed

- Corrected the CSS typo from `box-shdow` to `box-shadow`.
- Fixed the broken heading tag from `<h2>...<h2>` to a properly generated heading element.
- Added responsive layout support with a grid.
- Improved spacing, borders, focus states, hover states, and button usability.
- Refactored the card into a reusable `createPricingCard()` function.
- Added a click handler so the buttons respond when selected.

## Test Result

The updated code was saved in `pricing-card.html` and can be opened directly in a browser. The cards render from reusable data, resize responsively, and each button updates the status message when clicked.
