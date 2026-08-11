# Forge Master Tech Bot

This Windows bot controls Forge Master inside BlueStacks through ADB. BlueStacks may be
minimized or covered while the bot runs, but BlueStacks must stay running and Windows must
not hibernate. While active, the bot asks Windows to stay awake but still allows the monitor
to turn off normally.

## Behaviour

- Finishes an upgrade that was already running when the bot starts.
- Balances **Forge**, **Power**, and **Skills, Pets & Tech** by repeated visual tier.
- Maxes a complete tier in all three personal trees before advancing to the next tier.
- Recognises a new tier when the opening three-node pattern repeats.
- Never opens **Oh my god / clan tech**.
- Inside a tier, processes nodes from top to bottom and left to right.
- Maxes one node before advancing to the next node.
- Spends only the blue/red potion currency.
- Never presses **Skip**, **Cancel**, or any action containing the pink-diamond currency.
- Stops on any unrecognised screen or currency and saves a screenshot in `diagnostics`.

## Run

1. Start BlueStacks and Forge Master.
2. Keep BlueStacks in portrait orientation with Android Debug Bridge enabled.
3. Ensure BlueStacks does not pause the game when minimized. The bot prevents ordinary
   system sleep while it is running.
4. Launch `ForgeMasterTechBot.exe`. A console menu will open.
5. Choose **Dry Run** first. It may navigate, open nodes, and scroll, but it stops before spending
   potions or claiming a completed upgrade.
6. Once the dry run identifies the intended action, choose **Start Bot** and type `START` to
   confirm.

The BlueStacks window can then be minimized. Turning the monitor off is fine; putting the PC
to sleep is not. Minimize the bot's console window as well if desired. Press `Ctrl+C` in that
window for an emergency stop.

## Source development

The source requires Python 3.11+ with Pillow and NumPy:

```powershell
python -m unittest -v test_forge_master_bot.py
python forge_master_bot.py
```

The bundled executable uses BlueStacks' standard ADB path at
`C:\Program Files\BlueStacks_nxt\HD-Adb.exe`. A different path can be supplied through the
`FORGE_MASTER_ADB` environment variable.
