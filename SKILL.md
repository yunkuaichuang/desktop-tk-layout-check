---
name: desktop-tk-layout-check
description: Check a desktop Tk layout before you claim it done
---

# Check a desktop Tk layout before you claim it done

## Add up the window before you change it

- Compute the total height from every fixed row height plus the header and the footer before you change a layout.

- Reduce the row count or the row height or grow the window when the computed total exceeds the window height.

- Add the fixed column widths and keep their sum inside the window width so no control is pushed off the edge.

- Keep the window size and the row count in the same change note so a later edit can repeat the arithmetic.

## Use colours the target platform actually shows

- Choose header text that stays readable when the native theme ignores a custom background colour.

- Prefer dark text on a light header when the target platform may ignore a dark background.

- Show the product name once and remove the duplicate title text when a brand bar already shows the same name.

- Check every button and footer control stays inside the window after the change instead of assuming the layout fits.

## Use real file assets for icons

- Use a real icon file for a blank title icon with every pixel set to fully transparent.

- Never use an in-memory blank image for a title icon because it can render as a black square on Windows.

- Ship the icon file with the build and verify the file path resolves on the target machine.

## State what the local check cannot verify

- Treat a Linux virtual machine check as a layout arithmetic check only and never as a Windows rendering check.

- Ask the user to confirm the result on the target Windows or Mac device before you claim the change done.

- Keep the change marked as unverified until a target device screenshot or user confirmation shows the fix.

## Alternatives for better results

- Ask the user for one target device screenshot after a beautification change when you cannot run the target platform yourself.

- Change one layout variable at a time so a regression points to exactly one arithmetic or rendering cause.

- Keep a short layout note with window size and row and column totals beside the project code for the next layout change.
