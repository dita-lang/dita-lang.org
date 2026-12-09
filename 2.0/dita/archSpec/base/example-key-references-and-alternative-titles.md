---
author: OASIS DITA Technical Committee
---

# Example: Key references and alternative titles

Alternative titles specified directly on a key-referencing element take precedence over alternative titles supplied by the key definition for the same role.

In the following scenario, a key definition specifies two alternative titles, while the key-referencing element specifies one that uses a matching role:

```
<keydef keys="a">
  <topicmeta>
    <titlealt title-role="linking">Linking Title from Keydef</titlealt>
    <titlealt title-role="navigation">Navigation Title from Keydef</titlealt>
  </topicmeta>
</keydef>
<topicref keyref="a">
  <topicmeta>
    <titlealt title-role="navigation">Navigation Title</titlealt>
  </topicmeta>
</topicref>
```

The merged titles after processing would look something like this:

```
<titlealt title-role="navigation">Navigation Title</titlealt>
<titlealt title-role="linking">Linking Title from Keydef</titlealt>
<titlealt title-role="navigation">Navigation Title from Keydef</titlealt>
```

Any alternative titles in the key referencing element take priority over those in the key definition. In cases where only a single alternative title of a given role can be used, the first takes precedence, so the navigation title from the key definition has no effect.

**Parent topic:**[Examples of alternative-title processing](../../archSpec/base/examples-alternative-title-processing.md)

