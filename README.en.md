# SANFONA

*[Português](README.md)*

Firmware for the **M-VAVE SMK-37 Pro** keyboard that turns it into a Brazilian **forró accordion** (sanfona). The 37
keys are the right hand, the 16 pads are the basses and chords, and a fader is the bellows. A pé-de-serra trio
(zabumba and triangle) plays along in baião, xote, xaxado and arrasta-pé.

![The SANFONA mood board: the name in yellow letters and a record label in red, green and cream](.github/images/screenshot.webp)

**Status:** planning. There is no firmware to install yet.

- [`PLAN.md`](PLAN.md) (Portuguese): the plan, open decisions and phases.
- [`docs/moodboard/index.html`](docs/moodboard/index.html): a playable mood board in the browser, with screen,
  keyboard, basses, bellows, registers and the trio, all synthesized.

To open the mood board locally:

```bash
python3 -m http.server 8921 --directory docs/moodboard
```

Then open http://localhost:8921 in your browser.
