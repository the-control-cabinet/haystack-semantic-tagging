# Semantic Tagging of Home Assistant Points with Project Haystack (and Brick) (Design Stage)

**Giving every plant and zone point a machine-readable meaning, as smart-building platforms do: a site → equipment → point model tagged with Project Haystack markers (equip, point, sensor, temp, water, hot, leaving, …), with an optional Brick mapping. Analytics, FDD and graphics can then find 'the boiler's leaving water temperature' by its tags rather than by entity name.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-semantic%20tagging-blue)
![Status](https://img.shields.io/badge/Status-Design%20stage-yellow)

> **The short version:**
> - **Model:** site → equipment (boiler, cylinders ×2, UFH plant, zones, meters) → points.
> - **Tags:** Haystack markers on each point, e.g. boiler flow = `point sensor temp water hot leaving` + `equipRef → boiler`.
> - **Export:** a generated Haystack JSON/Zinc model and a CSV mapping, kept in this repo.
> - **Used by:** FDD rules, graphics and the BACnet object map, all built on the same tagged model.

**Portfolio position:** Management level · data modelling. Used by: [FDD rules](https://github.com/the-control-cabinet/fdd-rules-heating-plant) · [graphics](https://github.com/the-control-cabinet/plant-room-graphics-hmi) · [BACnet server](https://github.com/the-control-cabinet/plant-points-bacnet-server)

---

## Status at a glance

| Item | Status |
|---|---|
| Model levels (site → equipment → points) | ✅ Written ([doc 01](docs/01-model.md)) |
| Tagging rules for the main point types | ✅ Written ([doc 02](docs/02-tagging-rules.md)) |
| Mapping CSV (source of truth) | 🚧 Started: first point mapped ([data/tag-map.csv](data/tag-map.csv)) |
| Plant points (~40), then zones and meters; Haystack JSON export; FDD and graphics using tags | ⏳ To do |

## Why tag points

Every integration in a building uses its own names: `sensor.boiler_flow_temperature` in Home Assistant, `Plant.Boiler.FlowTemp` on BACnet, a register number on Modbus. Analytics, graphics and FDD rules written against those names break whenever something is renamed, and can't be reused on the next building. **Semantic tagging** describes what each point *is* (a hot-water leaving temperature sensor on a boiler) so software can find points by meaning. Project Haystack and Brick are the two standards used across the industry for this.

## The model

```mermaid
flowchart TB
    S["site: the house"] --> BO["equip: boiler"]
    S --> CL["equip: cylinder L"]
    S --> CR["equip: cylinder R"]
    S --> UF["equip: UFH plant<br/>(mixing valve, pump, manifold)"]
    S --> RC["equip: radiator circuits"]
    S --> ZN["equip: zones ×18"]
    S --> WM["equip: water meter"]
    S --> EM["equip: electricity / gas meters"]
    BO --> P1["point: flow temp"]
    BO --> P2["point: return temp"]
    BO --> P3["point: system pressure"]
    BO --> P4["point: demand"]
```

About **300 points** in total once zones and meters are included; the plant points come first.

## Tagging rules (examples)

| Point | Haystack tags | equipRef | Brick class (optional) |
|---|---|---|---|
| Boiler flow temperature | `point sensor temp water hot leaving` (°C) | boiler | `Leaving_Hot_Water_Temperature_Sensor` |
| Boiler return temperature | `point sensor temp water hot entering` | boiler | `Entering_Hot_Water_Temperature_Sensor` |
| System pressure | `point sensor pressure water` | boiler | |
| Boiler demand | `point cmd enable` (read-only status) | boiler | |
| Cylinder hot outlet temp | `point sensor temp water hot domestic` | cylinder | |
| Zone temperature | `point sensor temp air zone` | zone | |
| Zone setpoint | `point sp temp air zone` | zone | |
| Mains water flow | `point sensor flow water domestic` | water meter | |

## How it's used

1. The **mapping CSV** is the single source: HA entity → id, display name, tags, equipRef, unit, Brick class.
2. A small script generates **Haystack JSON** (and Zinc) for publication and validation.
3. Consumers query by tags instead of names, for example *all `temp sensor` points on equip `boiler`*:
   - [FDD rules](https://github.com/the-control-cabinet/fdd-rules-heating-plant): a rule like "low ΔT" finds the boiler's leaving and entering temperatures by tag.
   - [Plant-room graphics](https://github.com/the-control-cabinet/plant-room-graphics-hmi): symbols bind to tagged points, so renames don't break pages.
   - [BACnet server](https://github.com/the-control-cabinet/plant-points-bacnet-server): object names and units generated from the same table.

## Design decisions

- **One table, many outputs:** tags, BACnet names and graphics bindings all come from the mapping CSV, so they can't drift apart.
- **Haystack first, Brick as a column:** Haystack's marker tags are simpler to apply by hand; the Brick class is kept alongside for tools that expect it.
- **Plant before zones:** the ~40 plant points carry the FDD and graphics work, so they're tagged and validated first.

## Documents

| Doc | Contents |
|---|---|
| [01 Model](docs/01-model.md) | Site, equipment and point hierarchy |
| [02 Tagging rules](docs/02-tagging-rules.md) | Haystack tags per point class, with examples |
| [03 Export and use](docs/03-export.md) | Generating the model; consumers |

## Roadmap
- [ ] Equipment list and IDs
- [ ] Tag the plant points (~40) first, then zones and meters
- [ ] Generate Haystack JSON; validate
- [ ] Use the tags in the FDD rules and graphics

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| Semantic data modelling | Haystack site/equip/point model |
| Standards awareness | Project Haystack and Brick |
| Data engineering | Generated, validated model from a mapping |
| Analytics enablement | Tag-driven FDD and graphics |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*
