# BrawlerPad controls

The player overview is in the [README](../README.md). Touch test evidence is in
[TESTING.md](TESTING.md#touch-coverage).

## Touch controls

The touch model follows how Smash 64 is actually played. The unused D-pad is
gone, the left 47 percent of the screen creates a fresh analog stick at the
initiating touch, and the right side provides Z, A, B, Jump, L, R, and Start so
movement can be combined with shields, rolls, grabs, attacks, and aerials.
Short taps and stick flicks are retained across the game poll boundary.

- **Left:** touch anywhere in the left 47 percent to create a floating analog
  stick. It tracks that contact and disappears on release.
- **Right:** Z, A, B, one large Jump target, and an independent Start/R/L rail.
- **Pause:** a red Reset pill appears only while a battle is paused and sends
  the game's native A+B+Z+R reset chord with one touch.
- **Menu:** the persistent `•••` button remains available when gameplay controls
  are hidden.
- **Customize:** Settings → Input Mappings changes opacity and opens the editor
  for move, 70–150% resize, hide/show, reset, and save.
- **Profiles:** phone, landscape tablet, and tall/portrait tablet layouts persist
  separately.
- **Controllers:** gameplay touch controls hide automatically by default when a
  physical controller is connected. This can be disabled.

Every touch target feeds the same normalized SDL/ControlDeck player-one path as
physical controllers. Opening the native menu cancels held input and removes the
gameplay overlay until the menu closes.

## Settings on iPhone and iPad

The in-game Settings → Input Mappings page can enable or hide the touch
overlay, change its opacity, and open the layout editor. A physical controller
hides gameplay controls by default while leaving the native menu button
available. The settings sidebar sizes itself to its labels instead of clipping.

On iPhone, Settings uses a compact section picker instead of the tablet
sidebar, keeps the content at full width, and supports vertical finger-drag
scrolling anywhere in the active settings pane. iPad retains the persistent
sidebar and its larger tablet scale.

## Physical controllers

Build 2 repairs the engine-managed SDL2 controller lifecycle. The ControlDeck
manager reconciles current SDL controllers at startup, add, remove and remap
events, foreground resume, and a bounded active check. Valid instance IDs
retain their player slots. Stale handles are closed and removed. The sole
returning controller reclaims player 1, and additional controllers take the
next free slot. Removing a stale controller also removes it from the gameplay
map, so held button and axis state cannot survive disconnect.
