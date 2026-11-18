# Pitchview: see your seat before you book

An interactive demo of a cricket seat-booking app for an IND vs PAK ODI at the Narendra Modi Stadium, Ahmedabad.

- **Stadium map:** tap any block to see its price and how many seats are left
- **Seat picker:** choose 1–6 seats together, or let it pick the best available
- **3D view from your seat:** fly into the stadium and look around, with day/night, crowd and binocular modes
- **Live match mode:** a ball-by-ball simulation with scoreboard, commentary, big screens, a cheering crowd and a Mexican wave
- **Checkout and ticket** (demo only, no payment is taken)

Prices are indicative, based on reported face values for the 2023 IND v PAK match at this venue. Match details and seat availability are simulated.

## Run locally

```
node serve.mjs
```

Then open http://localhost:5173.

Built with plain HTML and [three.js](https://threejs.org/).
