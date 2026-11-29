# Macroni Agent Tool

A separate artifact from the Macroni desktop app, built from the same core code
(`macro_recorder/matching.py` and `macro_recorder/osapi.py`, unchanged). This exposes
that core as an MCP server: a small set of tools an AI agent can call directly, instead
of a human using a GUI.

## The idea

An agent driving a computer has a real, known weak point: reliably finding the same UI
element again after something on screen changes, without a slow or costly vision call
on every single step. This gives an agent one fast, local, offline primitive for that:
**find_and_click** -- give it a picture of a button, it finds that button on the screen
right now (even if a window moved) and clicks it.

## Tools

| Tool | What it does |
|---|---|
| `screenshot()` | Returns a base64 PNG of the current screen |
| `find_element(reference_image_base64)` | Finds a picture on the current screen. Returns `{found, x, y}` |
| `click(x, y, button="left")` | Clicks an exact position |
| `find_and_click(reference_image_base64, button="left")` | Finds, then clicks, in one call -- the main tool |
| `type_text(text)` | Types literal text |

## Install and run

```bash
cd macro-recorder/agent_tool
pip install -r requirements.txt
python server.py
```

## Tested

The core claim -- that `find_and_click` survives the screen changing between when the
reference picture was taken and when it's used -- was verified directly: a target
button's position was captured, the window containing it was then physically moved,
and `find_and_click` still correctly located and clicked the real button at its new
position (confirmed by the button's own click handler firing). `type_text` was
verified against a real focused text field.

Not yet run on real macOS or Windows hardware, same honest status as the rest of this
project's Windows support -- only logic-tested so far, here under Linux with real Tk
windows and real screenshots as stand-ins.

## Relationship to the desktop app

This does not replace or modify the Macroni desktop app in any way. It imports
`macro_recorder.matching` and `macro_recorder.osapi` directly and adds nothing to
them, so a fix to either one benefits both artifacts automatically.
