RAST HERE — mobile loading fix

The source JSON files already contain base64-encoded image textures and voice
audio. They remain in ./json/. Decoded JPEG and MP3 copies are in
./decoded_assets/ for inspection.

Fix made:
- Mobile/touch devices skip the expensive pre-render shader/scene warm-up
  that can leave the screen sitting at 99% on slower phones.
- Desktop warm-up remains enabled.
- HTML loads JSON from ./json/ and waits for voice JSON files before starting.
- Suspicious VBScript appended after </html> has been removed.

Upload all contents together to the web root:
index.html, game.js, json/, decoded_assets/, manifest.csv.

Open the site over HTTPS. Do not open index.html as a local file.

If it still remains at 99%, send a screenshot of the page and any error text.
The hosting configuration cannot be tested from here.
