# Plan coordinates

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=custom-cards&repository=plan-coordinates&category=plugin)

<!-- ha-marketplace:exclude-start -->

## Installation

Since Home Assistant 2026.11, HACS ships with Home Assistant as the **Marketplace** (Settings > Marketplace). It installs the card and registers the dashboard resource for you.

1. Open **Settings** > **Marketplace** (or HACS on an older version).
2. Search for **plan-coordinates** and select it.
3. Select **Download**, then reload your browser.

### Manual

1. Download `plan-coordinates.js` from the latest release.
2. Copy it to `<config>/www/plan-coordinates.js`.
3. Add a resource entry in your dashboard settings:

```yaml
resources:
  - url: /local/plan-coordinates.js
    type: module
```

<!-- ha-marketplace:exclude-end -->

Helper to display `left:` and `top:` to use as coordinates in entities in [picture-elements](https://www.home-assistant.io/lovelace/picture-elements/).

![plan](https://user-images.githubusercontent.com/7738048/42569358-ede62cae-8518-11e8-989e-25812e8b95f8.gif)

## ⚠️ Warning ⚠️
- This feature only works with Chrome that supports Event.path on MouseMove.
- Make sure your browser zoom is at 100% otherwise coordinates will fail to be accurate


**Example**
```yaml
- type: custom:plan-coordinates
```

To use with ```panel: true``` you can use ```vertical-stack``` which will display like normal, or ```horizontal-stack``` which will push the ```picture-elements``` to one side or the other.


```yaml
- title: Main Floor
    id: main-floor
    icon: mdi:wrench
    panel: true
    cards:   
      - type: vertical-stack
        cards: 
          - type: custom:plan-coordinates                    
          - type: picture-elements
            image: /local/floorplan/mainfloor.jpg
            elements:
              - type: state-icon
                entity: light.mudroom_light_level
                tap_action: toggle
                style:
                  top: 60%
                  left: 67%
```

