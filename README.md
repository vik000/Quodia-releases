# Quodia

Quodia is a Mac app that reads and edits MDQ documents: `.md` and `.mdq` files. Your pages stay ordinary files in a folder on your
computer.

This repository holds the downloads. Status: beta, for Mac only (macOS 11 or later).

## Install

1. On the [Releases page](../../releases/latest), download **Apple-chip** (M1 or newer) or **Intel**.
   Apple menu > About This Mac says which one the Mac has.
2. Open the downloaded file and drag Quodia onto Applications.
3. Open Quodia from Applications. macOS blocks it the first time, because the beta is not registered with Apple: press **Done**.
4. Open **System Settings > Privacy & Security**, scroll down to the line about Quodia, press **Open Anyway** and confirm.

This is needed once: later starts and updates open normally.

## First use

Choose a folder to work in: every page of the project is a file in it. These two are optional, and each person uses their own account:

- **Sync with GitHub**: sign in to GitHub from the app. Git is included.
- **The AI agent**: off until it is set up in **Settings > Agent**: with an Anthropic API key, or with your own Claude plan if you were invited.

## Updates

Quodia asks GitHub once a day whether there is a newer version, and installs it only if you say yes. It also reads the list of training
videos there (`videos.json`). The requests say nothing about you or your pages. **Quodia > Check for Updates Automatically** turns it off; **Check for Updates…** asks now.

## Remove

Move Quodia from Applications to the Trash. Its settings are in `~/Library/Application Support/dev.mdq.reader`. Your pages stay where
they are.
