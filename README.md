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
