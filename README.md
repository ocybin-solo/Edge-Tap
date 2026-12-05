# Edge-Tap

A touchpad input style you can test on your phone or with a Steam Controller.

**Try it here:** https://ocybin-solo.github.io/Edge-Tap/

On a phone or with a mouse, just open the link. For a Steam Controller, follow the setup below.

## Steam Controller setup

1. Add **Chrome** as a non-Steam game.
2. In your Steam library, right-click Chrome and go to **Manage → Controller Layout**. Set **both touchpads to JOYSTICK** input.
3. Make sure no Chrome window is open, then launch Chrome from your Steam library and go to the link above.

**Optional launch options** (right-click Chrome in your library, then Properties):

- Fullscreen: `--kiosk https://ocybin-solo.github.io/Edge-Tap/`
- Windowed: `https://ocybin-solo.github.io/Edge-Tap/`

## How it works

The touchpad is split into two zones: a **center circle** that works like a normal joystick, and an **outer ring** divided into wedge-shaped buttons (14 by default). Where your thumb first lands decides what the touch does for as long as it stays down.

### Center circle and outer ring don't mix

- **Touch starts in the center circle:** it behaves as a stick, and X/Y are read across the whole pad. The ring buttons are locked and dimmed, so steering can't trigger one by accident, even if your thumb drifts into the ring.
- **Touch starts in the outer ring:** it selects the wedge under your thumb and is never treated as stick movement.

Because the starting point decides everything, a sloppy edge touch can't turn into a button press and a button touch can't nudge the stick. The **Center size** slider changes how big the center zone is, so you can fit it to your thumb.

### Many controls from one thumb

Each ring wedge is more than an on/off button:

- **Tap** it for a plain press.
- **Touch and drag inward** to get a continuous value from 0 to 1. A value of 1 means you've dragged all the way across the pad. A sideways value from -1 to 1 is reported too.

You pick a control by where your thumb lands (the angle around the ring), then choose how much by how far you drag. That gives a single thumb a lot of precise, bindable controls without lifting off the pad. With the **Both** option, the left and right pads can each hold a wedge at the same time.

## The center dead zone problem

In joystick mode, a touchpad reports its position as stick axes, and an untouched pad also reads 0,0. So "no finger on the pad" and "finger exactly at center" look identical to a browser. When you drag across the center, the input can briefly look like you lifted your thumb, which cancels the gesture.

The page works around this in software:

- **Center zone:** if your last reading was close to the center, a zero is treated as a crossing, not a lift.
- **Center hold:** the gesture stays alive for a set time (default 150 ms) while waiting for the signal to return on the other side.

The tradeoff is that lifting your thumb near the center releases slightly late. If gestures still drop there, increase both sliders a little.

A proper fix would be a separate "finger is touching" signal from the controller, which would remove the ambiguity.



CREDITS : ocybin (idea and testing) & CLAUDE AI ( code ) 
