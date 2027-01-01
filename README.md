# Last Wall of Ming · 寸土

A third-person siege game set in the last years of the Ming dynasty. You are not the general. You are one soldier on the wall.

Play: https://lastwallofming.vercel.app (PC, keyboard and mouse or gamepad). Add `?lang=en` or `?lang=zh` to open it in a set language.

- Eight battles, from the Hun River (1621) to Jiangyin (1645), some won and some lost
- Three more modes: Last Stand, Night Scout, Commander
- True history after every battle, in English and Chinese

## How it is built

A static site with no build step and no server. `index.html` holds the game, `tex/` the textures and models, `vendor/` Three.js 0.180, `fonts/` the English typefaces. Vercel deploys every push to `main`. `vercel.json` sets the security headers.

## Credits

- Three.js, MIT licence (`vendor/three-LICENSE.txt`)
- Alegreya and Alegreya Sans, SIL Open Font License (`fonts/`); Noto Serif SC from Google Fonts
- Surface scans from ambientCG and Poly Haven, CC0
- Music written for this game and rendered from real instrument samples: VCSL and VSCO 2 Community Edition by Versilian Studios, CC0
- Head and skin base from MakeHuman, CC0

Game code and writing © 2027 JingLiang Lai. All rights reserved.
