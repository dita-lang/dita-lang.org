---
author: OASIS DITA Technical Committee
---

# Example: Reconciling map and topic alternative titles

Alternative titles from a topic reference take precedence over alternative titles in the referenced topic for the same role. Other roles specified by the topic are preserved.

In this scenario, the topic reference makes use of custom title roles that are recognized by the processor.

A `<topicref>` contains the following titles:

```
<topicref href="topic.dita">
  <topicmeta>
    <titlealt title-role="breadcrumbTitle">Doin' Stuff</titlealt>
    <titlealt title-role="longTitle">That thing you do when there's stuff that needs doing.</titlealt>
  </topicmeta>
</topicref>
```

The referenced topic has the following prolog:

```
<prolog>
  <titlealt title-role="subtitle">Doing Stuff</titlealt>
  <titlealt title-role="breadcrumbTitle flipbookTitle">Stuff</titlealt>
</prolog>
```

During processing, the two sets of alternative titles are merged, with the map's elements takig priority. The merged result could be expressed as follows:

```
<titlealt title-role="breadcrumbTitle">Doin' Stuff</titlealt>
<titlealt title-role="longTitle">That thing you do when there's stuff that needs doing.</titlealt>
<titlealt title-role="subtitle">Doing Stuff</titlealt>
<titlealt title-role="breadcrumbTitle flipbookTitle">Stuff</titlealt>
```

Note that title role of breadcrumbTitle is specified in both the map and the topic, and the map's value takes precedence. However, that same alternative title in the topic specifies an additional role of flipbookTitle, which is not overridden by the map, and remains the effective title for that role.

The equivalent merged alternative titles, with duplicates removed, would look as follows:

```
<titlealt title-role="breadcrumbTitle">Doin' Stuff</titlealt>
<titlealt title-role="longTitle">That thing you do when there's stuff that needs doing.</titlealt>
<titlealt title-role="subtitle">Doing Stuff</titlealt>
<titlealt title-role="flipbookTitle">Stuff</titlealt>
```

**Parent topic:**[Examples of alternative-title processing](../../archSpec/base/examples-alternative-title-processing.md)

