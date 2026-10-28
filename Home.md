# OnStar Token Helper

Gets your Chevy/GM car back into Home Assistant when GM blocks the [OnStar2MQTT add-on](https://github.com/BigThunderSR/homeassistant-addons-onstar2mqtt)'s automated sign-in:

```
🚫 Access Denied: GM's auth server blocked this sign-in attempt.
```

When that happens, the add-on stops and all your vehicle entities go **unavailable**. This tool fixes it in about two minutes:

- **You sign in to GM yourself**, in your normal browser. GM sees a person, not a robot.
- **The tool installs the new token** into Home Assistant and restarts the add-on.

The tool never sees your GM password.

## Pages

- [[Installation]]
- [[Walkthrough]] (step by step, with screenshots)
- [[How it works]]
- [[Troubleshooting]]

Website: https://papac0rn.github.io/onstar-token-helper/
