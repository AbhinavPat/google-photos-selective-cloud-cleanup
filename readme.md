# Selective Cloud Cleanup — Interactive Product Demo

A clickable **Google Photos–style** iPhone product prototype for the HBS Product Management final project. It is a simulation, **not Google Photos**. No real account or Google APIs are used. Built-in sample photos are bundled; optional user photo imports remain in local browser storage.

## Test drive

**BEFORE:** Select photo(s) → Delete / Keep on iPhone → Backup settings → Disable Backup → Open simulated browser → Delete Google copies → Add a new photo to see that backup is off; turning backup on and scanning can reupload removed items.

**AFTER:** Select two photos (e.g. Lake sunrise and Studio companion) → “Remove backup only” → Notice one safe and one blocked photo → Acknowledge loss of cloud features → Confirm → See backup remains ON → Add a new photo and run backup scan → View exclusions in Collections → Restore backup for selected item.

Other controls: Search, Collections, Account storage, Backup settings, Photo details, Import local photo, Reset scenario, independent state per mode.

## Technical notes

- Standalone HTML includes all CSS, JavaScript, and sample images; no build step or external dependency.
- State is saved in browser `localStorage` per visitor; it is not shared across devices.
- Privacy: no analytics and no network requests made by app code. Outbound hyperlinks to official Google help are only loaded when clicked.
- The proposed cloud-only deletion and per-photo exclusions are simulated in browser memory. Real implementation would need Google Photos backend changes and rigorous verification of accessible originals across Apple/Google services.
- The current flow is based on https://support.google.com/photos/answer/6128858?co=GENIE.Platform%3DiOS&hl=en . The 2026 mobile interface is approximated from publicly available screenshots; UI details change with release, region, or device.
