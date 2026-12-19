# NIGHT SHIFT — กะต้องห้าม

**[Play NIGHT SHIFT on itch.io](https://phuwadon663040128-2.itch.io/night-shift)**

A Thai-language survival horror game about managing the night shift at a convenience store. From midnight until 6 AM, monitor four CCTV feeds and keep three coworkers alive. Over three nights, raise ฿36,000 for your daughter's treatment.

## Play locally

Download [index.html](./index.html) and open it in a modern browser. All artwork, sound, styles and game logic are embedded. No build step or network connection is needed.

| Input | During a shift | Overtime offer |
| --- | --- | --- |
| 1 | Continue work | Accept overtime |
| 2 | Stop work | Let the employee rest |
| Space | Hold to restore power or tap in the green zone | Ask a volunteer to take over |

Press **H** for instructions, **P** to pause, **M** for sound and **R** to restart the night. The on-screen controls also support touch.

## Design

- Each camera has its own rule. A blue afterimage fades away, while a red-edged shadow moves between cameras.
- Overtime earns money but changes fatigue and trust. A coworker can step in to share the danger.
- Four endings depend on survival, completed work and money raised.

## Implementation

Built with vanilla JavaScript, HTML5 Canvas, CSS and the Web Audio API. Progress can be exported as a save code from the shop.

Developed as an AI-assisted rapid prototyping workshop project for Video Game Design. The prototype evolved through three iterations covering core mechanics, narrative choices and autonomous behavior.

**Content note** — Horror imagery, flickering lights and sudden sounds.
