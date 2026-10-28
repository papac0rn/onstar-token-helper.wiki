# How it works

GM's sign-in (Microsoft Azure AD B2C) blocks automated logins with bot detection. The add-on signs in with a hidden browser, which is exactly what gets blocked. This tool moves the sign-in to **you, in a real browser**, and does the rest itself.

1. **PKCE sign-in.** The tool starts a standard OAuth "authorization code + PKCE" sign-in with the same public client ID as GM's mobile app, and opens the GM page in your default browser.
2. **Catching the redirect.** After you sign in, GM sends the browser to `msauth.com.gm.mychevrolet://auth?code=…`. The tool registers itself as the handler for that link type (current Windows user only, no admin needed). The browser hands it the URL, and the tool checks that the `state` value matches this session.
3. **Token exchange.** The tool trades the one-time code, plus its secret PKCE verifier, for a token set (access, refresh and ID tokens). It saves them in the shape OnStarJS expects in `microsoft_tokens.json`.
4. **Delivery to HA.** Home Assistant has no API for writing files, so the tool runs a tiny web server on port 8766 for up to 2 minutes:
   - It serves the token **once**, from a random URL.
   - It answers **only** your HA's IP address.
   - It asks HA's built-in **Downloader** integration to fetch it, which saves it as `/share/<vehicle>/microsoft_tokens.json`.
5. **Start and check.** The tool starts the add-on and checks it stays running for 2 minutes:
   - **Accepted:** the add-on stays up and publishes your car's data.
   - **Rejected:** the add-on falls back to its own blocked sign-in and exits after one try. The tool then sets **start on boot** to manual, so restarts can't keep retrying and make GM's block worse.

## Security

- **GM password:** your GM password is typed into GM's own page and never passes through the tool.
- **The token:** it stays in memory on your PC and is never written to its disk.
- **Your HA access token:** it's stored encrypted with Windows DPAPI.
- **The firewall rule:** it allows only your HA box to reach one port.

## Credits

- [metheos/onstar_firefox](https://github.com/metheos/onstar_firefox), the Firefox extension this sign-in method comes from
- [BigThunderSR/OnStarJS](https://github.com/BigThunderSR/OnStarJS) and the [OnStar2MQTT add-on](https://github.com/BigThunderSR/homeassistant-addons-onstar2mqtt)
