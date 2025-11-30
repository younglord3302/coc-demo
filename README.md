# Clash of Clans Text-Based UI Game

A terminal-based game inspired by Clash of Clans, built with Python and the curses library.

## Features

- **Resource Management**: Gold, Elixir, and Dark Elixir
- **Building System**: Town Hall, Gold Mines, Elixir Collectors, Barracks
- **Army Training**: Barbarians, Archers, Giants, Wizards
- **Interactive TUI**: Navigate with arrow keys, upgrade buildings, train troops
- **Real-time Resource Collection**: Automatic resource generation every 10 seconds

## Installation

### Dependencies
- Python 3.x
- curses library (included in most Unix systems, for Windows: install `windows-curses`)

```bash
# On Windows (if curses is not available)
pip install windows-curses

# On most Unix systems, curses should be included
```

## Running the Game

Ensure your terminal window is sufficiently large (at least 80x25 characters) to display the game interface properly.

```bash
python coc_tui_game.py
```

**Note**: The game uses curses for terminal UI. If you encounter errors related to terminal size, resize your terminal window to be larger.

## Controls

- **↑/↓**: Navigate between buildings/troop types
- **Tab**: Switch between Buildings and Army modes
- **U**: Upgrade selected building (in Buildings mode)
- **T**: Train selected troop type (in Army mode)
- **Q**: Quit the game

## Game Modes

### Buildings Mode
- View and upgrade your village buildings
- Upgrade costs increase with building level
- Resources are generated automatically

### Army Mode
- View army capacity and troop counts
- Train different troop types
- Costs elixir to train troops

## Village Features

- **Town Hall**: Central building
- **Gold Mine**: Produces gold over time
- **Elixir Collector**: Produces elixir over time
- **Barracks**: Training facility for troops

## Troop Types

- **Barbarians**: 25 elixir each, melee units
- **Archers**: 50 elixir each, ranged units
- **Giants**: 150 elixir each, high health melee
- **Wizards**: 250 elixir each, ranged spellcasters

## Notes

- Resources are collected every 10 seconds automatically
- Army capacity is limited to 20 troops initially
- Building upgrades cost resources and increase production rates

Enjoy building your village and training your army!
# coc-demo
