---
description: Build and simulate a system on the BlockWerk canvas
argument-hint: <system to model, e.g. "PID speed control of a DC motor">
---

Model the system the user names with this command on the BlockWerk canvas.

Follow the blockwerk-simulation skill. Check the available blocks, build the whole
diagram with one `load_diagram`, then `run_simulation`: clients that show the
inline BlockWerk view run it there, and a paired tab runs it on the live canvas.
Without either, offer `connect_browser_tab`. Report the key results (rise time,
overshoot, steady-state error) from the tools, and end with the share link.
