# Key mappings editor

The Key mappings editor lets you map any PC keyboard key to any ZX Spectrum key or group of Spectrum keys. Each PC key can be mapped to one or more Spectrum keys.

In the default key mapping scheme some PC keys map to combinations of two Spectrum keys — for example, the PC key "+" is mapped to the Spectrum combination Symbol Shift + K (the Spectrum way to type "+"). You can name and save mapping schemes for later use, which is useful for games that do not allow in-game remapping.

![Key mappings example](https://github.com/user-attachments/assets/b9590022-1d99-4688-a334-e7e13c0d049a)  
*Example: the Key mappings editor window.*

## Mapping a key (step by step)

1. Click "Add key mapping...".
2. When prompted, press a key on your PC keyboard.
   - A new entry for the pressed PC key will appear in the key list and will be selected in the editor.
   - If the pressed key already has a mapping, that existing mapping will be found and selected instead.
3. Click "Edit..." to open the Spectrum keys dialog.
   - Choose which Spectrum key or combination should be emulated by the selected PC key.
   - The dialog shows the Spectrum keys and allows selecting single keys or key combinations.

![Spectrum keys dialog](https://github.com/user-attachments/assets/174433ad-672d-4788-8717-b174e64cdc0f)  
*Choose Spectrum key(s) to map to the selected PC key.*

## Saving and using mapping schemes

When you finish editing a scheme, click "Save as..." and give the scheme a name. Saved schemes are available from the dropdown at the top of the editor so you can quickly select a scheme for a specific game or use case.

## Tips and notes

- When key-to-joystick emulation is enabled, keys mapped to joystick controls take precedence over Spectrum-key mappings — a PC key assigned as a joystick control will act as joystick input rather than sending its Spectrum-key mapping.
- Mapping function keys (F1–F12) will be captured by the emulated machine and will prevent those keys' menu shortcuts from working; the menu actions remain accessible with the mouse.
- Some PC keys are mapped to Spectrum key combinations by default; you can override them or create additional mappings.
- Use descriptive scheme names (for example the game title) if you plan to reuse a mapping for a particular game.