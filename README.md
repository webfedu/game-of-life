# Game of Life

A small educational project: a graphical simulation of the Game of Life cellular automaton, built with Python and Tkinter.

## Features

- 25 × 25 cell grid.
- Toggle cells by clicking them.
- Start/pause and clear controls.
- Choose random cells or a built-in pattern.
- Live cells are colored according to their generation counter.
- The grid wraps at its edges, so cells on opposite borders are neighbors.

## Requirements

- Python 3.
- Tkinter, usually included with Python; some systems may require installing it separately.
- No third-party Python packages. `requirements.txt` is provided for compatibility with the usual dependency-install workflow.

## Run

From the project directory:

```bash
python window_run.py
```

If `python` does not point to the intended interpreter, use the Python 3 command available on your system (for example, `py -3 window_run.py` on Windows).

## Controls

- Click a cell to toggle its state.
- **Start / Pause** starts or pauses the simulation.
- **Clear** clears the grid.
- Use the pattern menu to choose a built-in pattern or a random grid.

## Project structure

- `life_model.py` — grid state, neighbor counting, generation updates, and patterns.
- `window_run.py` — Tkinter GUI and event handlers.

## Known limitations

- The birth rule in `life_model.py` currently creates a cell with either two or three neighbors. This differs from the classic Conway rule, which creates a cell only with three neighbors.
- The `glider gun` pattern does not fit in the 25 × 25 grid at its current offset and can raise `IndexError`.
- There is no automated test suite yet.

## Ideas for improvement

- Correct the birth rule and add automated tests for the transition rules.
- Validate grid and pattern dimensions before loading a pattern.
- Separate the simulation model from global state and the Tkinter interface.
- Add a screenshot or GIF and instructions for running the tests.
