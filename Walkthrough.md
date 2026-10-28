# Step-by-step walkthrough

## 1. Open the tool

Double-click `onstar_token_helper.pyw` (or your desktop shortcut), then click **Sign in to GM and fix the add-on**.

![Tool window at start](images/01-start.png)

## 2. Sign in to GM in your browser

The tool checks Home Assistant, does any first-run setup, and opens GM's real sign-in page in your default browser.

![Tool while you sign in](images/02-signing-in.png)

Sign in like normal: email, password, and the text-message code if GM sends one. **Use the same GM account the add-on uses.**

## 3. Let the browser open the helper

At the end, the browser asks to open Python. Click **Open**. Ticking "Always allow" skips this question next time.

![Browser asks to open Python](images/05-browser-open.png)

This passes the one-time code from GM to the tool. Nothing else is shared.

## 4. Confirm the account

The tool shows which GM account signed in. If it matches the account in the add-on's `ONSTAR_USERNAME`, click **Yes**.

![Confirm the GM account](images/03-confirm.png)

## 5. Done

The tool sends the token to Home Assistant, starts the add-on, and watches it for two minutes.

![Done](images/04-done.png)

Your car's entities come back within a few minutes. The add-on renews the token by itself from now on. If GM blocks it again later (often around 60 days), just run the tool again.

Problems? See [[Troubleshooting]].
