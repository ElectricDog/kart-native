## What's new

- **Frame generation fixes from Banana Native:** generated frames now keep the game's colours (Mario Kart World's picture is sRGB, so they came out darker before), no black bands across generated frames on Turnip (found on an AYN Thor with T30), and the pacing no longer mistakes its own display waits for a slow game.
- **Render straight to memory is out of Game settings:** it was the slowest setup on the Thor (a third of race frames shown twice) and its one run ended in a low-memory close.
- **Recommended Thor setup with Hold 60 off:** Turnip Gen8 V39, Phone 720p, cap 60, Faster texture binding on. It showed about half the doubled frames of T30 at the same scene load.
- **To try for the smoothest picture:** Frame rate cap 30 plus Frame generation x2. The game keeps full speed at 30, and every refresh shows a frame, so motion is even (with a little more input delay).
