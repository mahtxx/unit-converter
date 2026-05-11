# Unit Converter

Convert between hundreds of units across 8 categories instantly — no internet required after first load.

🔗 **[Live Demo](https://mahtxx.github.io/unit-converter/)**

## Features

- ⚖️ 8 categories: Length, Weight, Temperature, Area, Volume, Speed, Data, Time
- 🔄 Swap from/to units with one click
- 📱 Quick reference section for common conversions
- ♾ Works both directions (edit either field)
- 🌡 Correct temperature conversion (not just scaling)
- 🔢 8 significant figures of precision

## How to Customize

### Add a new category
Add to the `CATS` object:
```js
Energy: {
  units: {
    J: 1, kJ: 1000, cal: 4.184, kcal: 4184, Wh: 3600, kWh: 3600000, BTU: 1055.06
  },
  refs: ['1 kcal = 4,184 J', '1 kWh = 3,600,000 J', '1 BTU = 1,055 J', '1 cal = 4.184 J']
}
```
Then add a button in the HTML:
```html
<button class="cat-btn" data-cat="Energy">Energy</button>  <!-- update JS loop -->
```

### Change decimal precision
```js
document.getElementById('toVal').value = +result.toPrecision(10); // was 8
```

### Add a currency converter
Currencies need live rates — fetch from an API:
```js
const rates = await fetch('https://api.exchangerate.host/latest').then(r=>r.json());
```

## Tech Stack
- Vanilla HTML/CSS/JS
- No external libraries
- All conversion factors hardcoded for offline use
