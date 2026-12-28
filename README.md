# FPV Battery Manager

A German-language flight log for FPV pilots. Track individual packs by name, cell count, capacity and manual status. Record flight dates, durations and notes, then compare flight counts across packs.

## Quick start

Open index.html in a modern desktop browser or serve this folder with GitHub Pages. No build, dependencies or account required to use the app.

1. Choose **Akku hinzufügen** and give each physical pack a unique name.
2. Select **+ Flug** after landing. Saving a flight sets the status to **Geflogen**.
3. Use **Bearbeiten** to update the status manually. Deleting a flight does not change it.
4. Use **Backup** to download a JSON file. **Import** replaces all local entries after confirmation.

Data lives in browser localStorage for the current origin. Local file storage varies by browser. Export before switching devices, clearing browser data or moving to a hosted URL. Keep backups private. The app does not measure battery health or voltage.

## Contributing

Open an issue with reproduction steps or submit a pull request. Test adding a battery, logging a flight, reloading and restoring a backup before submitting changes.

Released under the MIT License.
