# EDAV Final Trainer

Interactive practice for the STAT GR5702 (Exploratory Data Analysis & Visualization) final exam (Thu Dec 10, 2026, in class). It started as midterm practice; the final is cumulative but weighted toward the second half, so post-midterm topics now dominate.

**Use it:** open `index.html` in any browser. It's one self-contained file, so it works offline.

## Features
- **Practice:** random questions by topic, including freshly generated plot and data questions (histograms, boxplots, QQ plots, mosaic plots, parallel coordinates, and more). Each answer comes with an explanation.
- **Review missed:** go back over questions you got wrong.
- **Mock final:** 33 questions, about two-thirds from post-midterm topics (alluvial, color, biplots/PCA, spatial, time series, missing data, logistic regression, PDP/ICE, Shapley), with a 75-minute timer.
- **My midterm:** the questions missed on the actual midterm (Version B), re-asked with the correct answer and why the chosen answer was wrong.
- **Sample midterm:** the 2026 sample midterm with an answer key and explanations.
- **Cheat sheet:** post-midterm topics first, then the first-half rules.
- **Stats:** accuracy by topic. Progress is saved in your browser's localStorage, and you can reset it from the Stats tab.

Keyboard: `A`–`D` or `1`–`4` to answer; `Enter`, `N` or `→` for the next question.

## Building from source
```
python3 src/build.py   # writes index.html
```
- `src/bank.js`: static question bank (first half)
- `src/bank_final_*.js`: post-midterm question banks (loaded automatically)
- `src/midterm_b.js`: missed midterm questions (figures `qb*.png`)
- `src/sample.js`: sample midterm questions
- `src/gen.js`: random question generators
- `src/app.js`: UI logic
- `src/template.html`: page and styles

## Mobile use
Open the published site in your phone or tablet browser. Topics and practice options
start collapsed on smaller screens; tap the heading to expand them. Answer choices
and exam controls work by touch, and wide data tables scroll horizontally within
the card. Browser zoom remains available for inspecting plots.

Progress is stored in the current browser and does not sync between devices.
This is a responsive website, not a native iOS or Android app.
