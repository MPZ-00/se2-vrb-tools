# se2-vrb-tools
Offline tools for Space Engineers 2 save files. Read, inspect and repair saves without the game running.

Right now it can:
- parse and verify `.vrb` archives (the SE2 save container format)
- remove the "altered with Debug Menu" mark from a save
- list the type and field names stored in a save

## Setup
Install [uv](https://docs.astral.sh/uv/). `uv run` sets up Python and the dependencies on first use.

Without uv, use Python 3.11+ and replace `uv run` with `.venv\Scripts\python` in the commands below:
```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
```

## Usage
Close Space Engineers 2 first. Saves live in `%AppData%\SpaceEngineers2\AppData\SaveGames`.

Remove the debug menu mark:
```
uv run tools\unflag.py "%AppData%\SpaceEngineers2\AppData\SaveGames\<save>" --dry-run
uv run tools\unflag.py "%AppData%\SpaceEngineers2\AppData\SaveGames\<save>"
```
It backs up the touched files to `%LocalAppData%\se2-vrb-tools\backups` before writing. Don't open the debug menu (Ctrl+F12) in that save again, or the mark comes back.

If the game is running, it warns and changes nothing. Pass `--force` to patch anyway, but only from the main menu. If you opened the debug menu or loaded a marked save since starting the game, restart it before you load the cleaned save, or the next save gets marked again.

Inspect archives:
```
uv run tools\inspect_vrb.py "<save>\sessioncomponents.vrb" --names
```

## How it works
See [docs/vrb-format.md](docs/vrb-format.md) for the file format and checksum details.

## Disclaimer
Editing saves can break them. Keep backups. Not affiliated with Keen Software House.

## License
AGPL-3.0, see [LICENSE](LICENSE).
