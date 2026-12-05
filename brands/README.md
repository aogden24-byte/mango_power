# Brand assets

Icon/logo for the `mango_power` integration, laid out exactly as the
[home-assistant/brands](https://github.com/home-assistant/brands) repo expects.

```
custom_integrations/mango_power/
  icon.png       256x256
  icon@2x.png    512x512
  logo.png       512 wide
  logo@2x.png    1024 wide
```

To make the icon show in Home Assistant (Settings → Devices & Services) and in
HACS, copy `brands/custom_integrations/mango_power/` into a fork of
`home-assistant/brands` at the same path and open a PR. HA/HACS pull brand
images from that repo, not from the integration repo, so these files live here
only as the ready-to-submit source.
