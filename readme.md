# Selective Cloud Cleanup — Interactive Product Demo

A clickable **Google Photos–style** iPhone product prototype for the HBS Product Management final project. It is a simulation, **not Google Photos**. No real account or Google APIs are used. Built-in sample photos are bundled; optional user photo imports remain in local browser storage.

## Publish a usable URL for your paper (fastest method)

1. Download **Google_Photos_Deploy_Ready.zip** and save it locally.
2. Open **https://app.netlify.com/drop**.
3. Drag the downloaded ZIP onto Netlify Drop. If your browser or account asks for a folder instead, unzip it first, then drag the folder containing `index.html`.
4. Netlify will provide a public URL ending in `.netlify.app`. Save or claim the site in your Netlify account so you can manage it.
5. Open the URL in an incognito window and on your phone to verify it works; copy it into your project as a hyperlink.

Suggested caption in the paper:

> **Interactive before/after demo:** [Insert your Netlify URL]. Compare Google Photos' documented cloud-only deletion workaround (“Before”) with Selective Cloud Cleanup (“After”). This is an unofficial educational simulation using fictional data; it does not alter real photos or Google accounts.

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
- The application is not endorsed by Google. Avoid presenting it as an official app or screenshot.

For editing the design, use the source-code ZIP. The production-ready HTML is a generated single-file build.
