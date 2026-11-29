---
name: blockwerk-simulation
description: Model, simulate and analyse dynamic systems in BlockWerk (control loops, PID tuning, transfer functions, state-space models, step responses, Bode or FFT analysis) when the user asks for a block diagram or a simulation.
---

# Simulating with BlockWerk

BlockWerk is a browser-based block-diagram simulator. The `blockwerk` MCP server
keeps a private diagram for each conversation. Where the client can show it, the
server also shows that diagram, running, in an inline view in the chat.

## Three ways a call is served

- **The conversation's own diagram (no tab).** These tools always work:
  `get_available_blocks`, `get_templates`, `get_engine_status`,
  `load_diagram`, `load_template`, `add_block`, `connect_blocks`,
  `update_params`, `move_block`, `delete_block`, `clear_canvas`, `batch_commands`,
  `describe_canvas`, `analyze_topology`, `export_diagram`, `get_share_link` and
  `connect_browser_tab`.
- **The inline view.** In clients that show the BlockWerk view,
  `run_simulation` runs the diagram in that view on the user's device, and
  `get_signal_data` and `calculate_metrics` then read that run. In clients
  without the view, those three need a tab.
- **A paired blockwerk.tech tab.** Everything else uses the full engine in the
  user's browser tab: optimisation, PID auto-tuning, FOPDT identification, Bode
  and FFT data, spec masks, code generation, layout, undo/redo, architect memory
  and background jobs. Without a tab these tools return a message saying so.

## Pairing a tab

`connect_browser_tab` returns a one-time link, valid for 10 minutes. The user
opens it, allows the connection in that tab, and from then on every tool runs
there, on their live canvas. Offer it when the user asks for a tool from the
last group, or wants results in a client without the inline view. Never report
a result from a tool that returned the "no tab" message.

A connector URL copied from **Connect AI** on blockwerk.tech is already tied to
the user's tab; it needs no link.

## Building a diagram

1. `get_available_blocks` lists the real block types and port ids. Never guess
   them.
2. `load_diagram` builds a whole diagram in one call, the fastest and most
   reliable route; every connection needs its own unique `id`. For small edits:
   `add_block`, `connect_blocks`, `update_params`.
3. `get_share_link` returns a blockwerk.tech link that opens the same diagram.
   Nothing is uploaded; the diagram travels inside the link.

`load_diagram`, `load_template`, `clear_canvas`, `delete_block` and
`tidy_layout` replace or remove work; they are marked destructive, so the client
may ask the user to confirm (in a paired tab the first four also ask there). Prefer one `load_diagram` over many deletes.
`update_params` answers with every value it replaced, previous and new, so a
change can be set back with the same call.

## Reading results

After `run_simulation`, read real values with `get_signal_data` or
`calculate_metrics` (paired: also `evaluate_spec_mask`). If something looks
wrong, `explain_simulation` (paired) before changing parameters. Report numbers
from these tools, not from expectation or from what the view appears to show.

## Tuning (paired tab)

- One parameter: `optimize_parameters`. Several (e.g. Kp, Ki, Kd):
  `optimize_multi_parameter`. No plant knowledge: `auto_tune_pid`.
- Plant identification from a step response: `identify_fopdt`.
- Long runs: `start_optimization`, then `get_job_status`.
- Without a tab, tune by hand: `update_params`, `run_simulation`,
  `calculate_metrics`, repeat.

## Code export (paired tab)

`generate_code` emits C++/Arduino, Python or Rust from the diagram. InPort and
OutPort blocks mark the hardware I/O boundary.
