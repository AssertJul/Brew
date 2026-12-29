# Brew it yourself

**Brew it yourself** is a mobile-friendly brew guide. It currently includes James Hoffmann's **Better 1 Cup** and **Ultimate V60** recipes, with a structure designed to support locally stored custom instructions for additional brew methods in the future.

**[Open the live app](https://assertjul.github.io/Brew/)**

## Features

### Recipe selection

- Choose between two V60 recipes:
  - **Better 1 Cup** — for 15–18g of coffee
  - **Ultimate V60** — a fixed 30g recipe for sharing
- Switch recipes from the recipe overview with the **All recipes** button.
- Better 1 Cup includes a dose calculator; both recipes provide a step-by-step timeline and brewing tips. The brew timer highlights the current step, with audio cues for bloom, pour starts and ends, pauses, and the end of the brew.
- Start opens a guided brewing screen with the timer integrated into the timeline. The connecting line fills as time passes, and completed steps show green checkmarks.
- Each recipe keeps its elapsed timer and current step when you leave the guided screen or switch recipes. Leaving the guided screen pauses the timer.
- Timer state and the Better 1 Cup dose are kept in memory while the page remains open; refreshing or closing the page resets them.

### Better 1 Cup calculator

- Adjust the coffee dose from **15g to 18g** in 0.5g steps.
- Use the **1:16.67 ratio** to calculate the total water.
- Display the scaled bloom, each of the four pour targets, and the cumulative total in grams.
- Rounded targets are used throughout the interface.
- Compare all supported doses in the adaptation table, with the currently selected dose highlighted.

### Brew timer and timeline

- Start, pause, resume, and reset the brew timer.
- The timer updates once per second and includes a visual progress bar.
- The brew timeline highlights the active step as it changes.
- The line fills between steps in proportion to elapsed time, and each completed step animates into a green checkmark. Reduced motion disables the animation and updates the line once per second.
- The Better 1 Cup guide uses a 3:00 drawdown target.
- The Ultimate V60 guide uses a 3:30 drawdown target.
- The timer can continue to the target; drawdown may take longer, so the target is a guide rather than a cutoff.

### Better 1 Cup timeline

The 15g starting recipe uses 250g of water. Other doses are scaled proportionally at 1:16.67:

| Stage | Timing |
| --- | --- |
| Bloom | 0:00–0:10 |
| Swirl | 0:10–0:15 |
| Bloom wait | 0:15–0:45 |
| Pour 1 to 40% | 0:45–1:00 |
| Pause | 1:00–1:10 |
| Pour 2 to 60% | 1:10–1:20 |
| Pause | 1:20–1:30 |
| Pour 3 to 80% | 1:30–1:40 |
| Pause | 1:40–1:50 |
| Pour 4 to 100% | 1:50–2:00 |
| Final swirl | 2:00–2:05 |
| Drawdown | 2:05–3:00 |

The adaptation section also lists the bloom and pour increments for every 0.5g dose from 15g to 18g.

### Ultimate V60 timeline

The fixed recipe uses 30g of coffee and 500g of water:

- Bloom: 60g
- First pour: from 60g to 300g
- Second pour: from 300g to 500g

| Stage | Timing |
| --- | --- |
| Spiral bloom | 0:00–0:10 |
| Swirl until even and lump-free | 0:10–0:20 |
| Bloom wait | 0:20–0:45 |
| Pour 1 to 300g | 0:45–1:15 |
| Pour 2 to 500g | 1:15–1:45 |
| Stir gently in each direction | 1:45–1:50 |
| Wait for the water level to fall | 1:50–2:05 |
| Swirl two or three times | 2:05–2:10 |
| Drawdown | 2:10–3:30 |

### Audio cues

The app uses the Web Audio API to generate cues locally:

- A two-tone cue for Start and Bloom
- A button-click cue for Start, Pause, and Resume
- A high ping for pause, wait, and final swirl steps
- A flowing tone at the start of pours
- Two descending tones when a pour ends
- Three descending tones when the drawdown target is reached

Audio plays only in browsers that support Web Audio and after a user interaction allows it.

## Brewing notes

### Better 1 Cup

- Start with a light–medium roast, a medium-fine grind, and water at 100°C / 212°F.
- Use a paper filter.
- Rinse and heat the filter and brewer, discard the rinse water, flatten the coffee bed, and create a small well in the middle.
- Pour in steady circles.
- Gently swirl after the bloom and after the final pour.
- Taste the result and adjust the grind; drawdown and taste may vary from brew to brew.

### Ultimate V60

- Start with a medium roast, a medium-fine grind, and filtered water at 100°C / 212°F.
- Use a V60, paper filter, gooseneck kettle, scale, and spoon.
- Rinse and heat the filter and brewer, discard the rinse water, add 30g of coffee, flatten the bed, and make a small well before taring the scale.
- Spiral out from the well during the bloom, then swirl until the mixture is even and lump-free.
- Pour in the center and outward, then in circles until the brewer is full.
- Stir gently in both directions without creating a whirlpool.
- Wait for the water level to fall enough to swirl, then swirl two or three times.

## Using the app

1. Open the page.
2. Select **Better 1 Cup** or **Ultimate V60**.
3. For Better 1 Cup, choose a dose with the slider.
4. Use **Start** to open the guided screen and begin; use **Pause** to stop temporarily and **Reset** to return to 0:00.
5. Follow the highlighted timeline and water targets.
6. Use **Recipe overview** to leave the guided screen and pause the timer. Choose **Resume brew** to continue, or **All recipes** to switch recipes.

## Running locally

The app is a standalone `index.html` file with no build step or external package dependencies.

```bash
git clone https://github.com/AssertJul/Brew.git
cd Brew
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Credits

The recipes and techniques are credited to **James Hoffmann**. This page is an interactive presentation of:

- [AeroPrecipe: James Hoffmann's Better 1 Cup V60 Technique](https://aeroprecipe.com/recipes/james-hoffmann-better-1-cup-v60-technique)
- [Honest Coffee Guide: James Hoffmann V60 Recipe](https://honestcoffeeguide.com/brew-recipes/james-hoffmann-v60/)
- [James Hoffmann's original V60 video](https://www.youtube.com/watch?v=1oB1oDrDkHM)

## Disclaimer

This is a personal, non-commercial project with no affiliation to James Hoffmann. It does not claim ownership of the recipes or techniques, and it does not monetize this material.
