# Zigbee Network Manager for Zigbee2MQTT

See and manage your Zigbee2MQTT network from Home Assistant: devices by room and floor, the bindings each device really holds, groups, and what each device supports. All in one place, next to the rest of your home.

> 📖 **[Guide](https://lab.solgaard.uk/zigbee-network-manager/)**

> **Beta.** This is an early release. It's built from [ZHA Bindings Manager](https://github.com/hsolgaard/zha-bindings-manager), which does the same for ZHA networks. Tell me what works and what doesn't in [Issues](https://github.com/hsolgaard/zigbee-network-manager/issues).

## Why this exists

Zigbee is a really useful standard, but a lot of devices don't implement it fully, and binding is where it shows most: one remote works with a light directly, another accepts the binding and ignores it, a third only works through a group. This project is three connected parts, with three aims:

1. **Make binding easy.** [ZHA Bindings Manager](https://github.com/hsolgaard/zha-bindings-manager-integration) (ZHA) and [Zigbee Network Manager](https://github.com/hsolgaard/zigbee-network-manager-integration) (Zigbee2MQTT) let you create and see bindings, and spot problems in your network, without needing to know the Zigbee internals.
2. **Pool what owners find.** The [Zigbee Capabilities Database](https://zigbee.solgaard.uk) collects what happens in real homes, so you can see which devices actually work together before you buy or bind them. The [Zigbee Capabilities Scanner](https://github.com/hsolgaard/zigbee-capabilities-scanner) lets you contribute without either manager.
3. **Give manufacturers clear evidence.** When many homes report the same problem, it's hard to ignore. More in the [Guide](https://zigbee.solgaard.uk/guide.html#why).

## What it does

- **Map and floor plan** of your Zigbee devices and the bindings between them.
- **Live bindings.** It reads each device's own binding table, so you see what's really on the device, not what was set up once.
- **Bind and unbind** by dragging one device onto another, or with the guided setup for a remote and the lights it controls. Every change is checked on the device afterwards.
- **Groups**: create them, add and remove members, and bind remotes to them.
- **Health checks**: bindings to devices that no longer exist, duplicates, and other problems, explained in plain words.
- **Name a new device and choose its room** in one step. The name changes in Zigbee2MQTT and Home Assistant together, and its entities are renamed to match.
- **Check what a device supports** and share it anonymously with the [Zigbee Capabilities Database](https://zigbee.solgaard.uk), so the next person knows what a model really does before buying it.

Changes go through Zigbee2MQTT's own requests, so Zigbee2MQTT's frontend shows the same bindings and groups.

### With the integration

The [Zigbee Network Manager integration](https://github.com/hsolgaard/zigbee-network-manager-integration) includes this card and adds what has to run in Home Assistant itself: a sidebar page, your data kept in Home Assistant (the same on every browser and phone, and in its backups), warnings when a binding is lost with a button to put it back, device settings backups, and Replace a device. If you install the integration, you don't need this card as well.

## What you need

- Zigbee2MQTT, connected to Home Assistant through Home Assistant's MQTT integration.
- An administrator account in Home Assistant (the card talks to Zigbee2MQTT over Home Assistant's MQTT connection, which only administrators can use).

Nothing else to install: no add-on, no extension in Zigbee2MQTT.

## Install

### HACS (custom repository)

1. HACS → ⋮ → **Custom repositories**. Add `https://github.com/hsolgaard/zigbee-network-manager`, type **Dashboard**.
2. Search for **Zigbee Network Manager** and download it.
3. Reload your browser.

### By hand

1. Copy `zigbee-network-manager.js` into your Home Assistant `config/www/` folder.
2. Settings → Dashboards → ⋮ → **Resources** → Add resource: `/local/zigbee-network-manager.js`, type **JavaScript module**.

## Add the card

Add a manual card to a dashboard (a full-width panel view works best):

```yaml
type: custom:zigbee-network-manager-card
```

If your Zigbee2MQTT base topic isn't `zigbee2mqtt`, add it:

```yaml
type: custom:zigbee-network-manager-card
base_topic: my-zigbee
```

## Source

The card is built from the [ZHA Bindings Manager source](https://github.com/hsolgaard/zha-bindings-manager), which holds both products. This repository holds the released builds.

## Licence

Zigbee Network Manager is released under the [GNU Affero General Public License v3.0](LICENSE). You can use, study, change and share it. If you share a changed version, or run one for others, you must publish your source under the same licence and keep the credits intact.

Copyright © 2026 hsolgaard.
