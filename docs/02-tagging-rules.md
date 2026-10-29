# 02 Tagging rules

[← Back to README](../README.md)

| Point | Haystack tags | equipRef |
|---|---|---|
| Boiler flow temperature | `point sensor temp water hot leaving` (unit °C) | boiler |
| Boiler return temperature | `point sensor temp water hot entering` | boiler |
| System pressure | `point sensor pressure water` | boiler |
| Boiler demand | `point cmd enable` (read-only status) | boiler |
| Cylinder hot outlet temp | `point sensor temp water hot domestic` | cylinder |
| Zone temperature | `point sensor temp air zone` | zone |
| Zone setpoint | `point sp temp air zone` | zone |
| Mains water flow | `point sensor flow water domestic` | water meter |

**Brick (optional):** e.g. `brick:Leaving_Hot_Water_Temperature_Sensor` for boiler flow. A mapping column in the CSV.
