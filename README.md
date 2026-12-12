# CASE DROP v1.3

Mobile-first PWA prototype for iPhone Safari.

## v1.3 changes
- Clicker upgrades now have exponential pricing and a level cap of 20.
- Wheel now has a visible spin animation and red/green outcome.
- Rocket has a manual stop and automatic round end.
- Plinko has a falling-ball animation.
- Mines supports selectable mine counts and locks the board after a loss.
- Higher/Lower tracks streaks.
- Cow has 10 animated steps.
- Case Battle supports case selection and opening animation.
- CryptoUp has line/candlestick chart switching.
- Market blocks buying your own listings; cross-player trading requires a backend.
- Improved iPhone touch handling without disabling pinch zoom.

## Important limitations
This is still a local browser prototype using localStorage. It has no server, shared accounts, real multiplayer, or global marketplace. Chance-based games are presented as no-wager arcade practice: Stars/KG are not staked or paid out by these game rounds. Stars and KG remain virtual in-app balances for other demo features. Client-side admin prompts are not secure.

## Deploy
Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `README.md` to the repository root and commit. Then open the GitHub Pages URL in Safari and refresh the installed PWA.
