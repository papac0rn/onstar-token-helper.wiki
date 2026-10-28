# Troubleshooting

**The tool's log is at `%LOCALAPPDATA%\OnStarTokenHelper\log.txt`.** It never contains tokens or passwords.

| Message / symptom | What to do |
|---|---|
| Browser never opens | Check the tool window for a message. It stops before the browser if Home Assistant can't be reached or the access token is wrong. Click **Settings** to fix either. |
| Nothing happens after signing in to GM | The browser's "Open Python?" box may be hidden or was cancelled. Run the tool again and click **Open** this time. |
| Tool seems stuck after sign-in | The account confirmation box may be behind your browser. Check the taskbar. |
| "Sign-in reply did not match this session" | Close every tool window and start again. |
| "OnStar Token Helper is already open" | Use the window that's already open; check the taskbar. |
| "Firewall rule was not added" | You clicked **No** on the Windows permission box. Run again and click **Yes**. |
| "Home Assistant never fetched the file" | HA couldn't reach this PC on port 8766. Check that the PC and HA can reach each other (different VLANs may need a rule) and that other security software isn't blocking the port. |
| "The add-on did not accept the token and stopped by itself" | Most often you signed in with a **different GM account** than the add-on's `ONSTAR_USERNAME`. Check the add-on log, then run again with the right account. The add-on's start-on-boot is set to manual until a run succeeds. |
| GM page itself says Access Denied | Rare in a normal browser. Wait a few hours, or try a different browser. |

## Undo everything

- **Add-on:** set `TOKEN_LOCATION` back to `/ssl/vehicle1` in its Configuration tab.
- **Downloader:** remove it in Settings → Devices & services, if nothing else uses it.
- **Firewall rule:** remove "OnStar Token Helper" in Windows Defender Firewall → Inbound Rules.
- **Link handler:** delete the registry key `HKEY_CURRENT_USER\Software\Classes\msauth.com.gm.mychevrolet`.
- **Saved settings:** delete the folder `%LOCALAPPDATA%\OnStarTokenHelper`.
