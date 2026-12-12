# Amelia's Holiday Quest

A 3D holiday trivia board game, designed by Amelia.

Hit the dice block and hop around an island that goes through a year of holidays: Thanksgiving, Christmas, Valentine's Day, St. Patrick's Day, the Fourth of July and Halloween. Every space you land on asks a trivia question, and the questions get harder (Medium → Hard → Expert → Extreme) the closer you get to the party castle in the middle.

**Play it:** https://pinkmyst.github.io/amelias-holiday-quest/

## How to play

- Hit the dice block and hop that many spaces.
- Answer right to earn coins. Answer wrong and you hop back to the start of that holiday.
- Pass a present to grab diamonds.
- Spend coins and diamonds on new characters.
- Reach the castle to unlock the rarest character, the Holiday Dragon.
- Unlock **Brain Break** mini-games with diamonds: Present Catch, Ghost Pop, Holiday Match, Firework Echo, Turkey Dash and Lucky Math.

## Camera

- **Follow**, **Eyes**, **Top** and **Map** views
- Drag to spin 360°, pinch or scroll to zoom, double-tap to reset

## Tech

- One `index.html` file
- 3D with [three.js](https://threejs.org/) r128 from cdnjs
- Music and sound effects are generated live with the Web Audio API, so there are no audio files
- Progress is saved in the browser's local storage
