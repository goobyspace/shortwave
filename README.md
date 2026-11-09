# Shortwave

WoW Addon that lets you create playlists of music, ambience & sounds as well as play these playlists for your whole group.

# Developing

To update the data to more recent versions of WoW, run the following command:

```
npm start
```

This will fill the ShortWave_Data folders with the most recent sound files taken from the latest listfile in the [wowdev listfile repo](https://github.com/wowdev/wow-listfile).

All settings rows (section headers, checkboxes, dropdowns, and buttons) use Shortwave-specific XML templates to avoid sharing pooled frames with Blizzard's protected settings controls. Keep every row type isolated when changing the settings UI.

After updating, reload the UI and check that opening Shortwave settings, changing a setting, and switching to Blizzard's Social settings does not trigger `ADDON_ACTION_FORBIDDEN`.