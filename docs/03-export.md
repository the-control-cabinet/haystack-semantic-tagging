# 03 Export and use

[← Back to README](../README.md)

1. A mapping CSV ([data/tag-map.csv](../data/tag-map.csv)) is the source: HA entity → tags → equipRef.
2. A small script generates **Haystack JSON** (and Zinc) for publication.
3. Consumers query by tags, e.g. *all `temp sensor` points on equip `boiler`*, rather than hard-coded entity names.
