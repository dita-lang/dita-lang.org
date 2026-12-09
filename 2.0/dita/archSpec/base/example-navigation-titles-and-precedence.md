---
author: OASIS DITA Technical Committee
---

# Example: Navigation titles and precedence

Navigation titles specified in a map take precedence over navigation titles in referenced topics. Linking titles provide a fallback when no navigation title is available.

Consider the following series of topic references:

```
<topicref href="topic-one.dita"/>
<topicref href="topic-two.dita">
  <topicmeta>
    <titlealt title-role="navigation">Topic Two (Map navigation title)</titlealt>
  </topicmeta>
</topicref>
<topicref href="topic-three.dita">
  <topicmeta>
    <titlealt title-role="linking">Topic Three (Map linking title)</titlealt>
  </topicmeta>
</topicref>
<topicref href="topic-four.dita">
  <topicmeta>
    <titlealt title-role="linking">Topic Four (Map linking title)</titlealt>
  </topicmeta>
</topicref>
```

The four topics are defined as follows:

```
topic-one.dita:
<topic id="one">
  <title>Topic One</title>
</topic>

topic-two.dita:
<topic id="two">
  <title>Topic Two</title>
  <prolog>
    <titlealt title-role="navigation">Topic Two (Topic navigation title)</titlealt>
  </prolog>
</topic>

topic-three.dita:
<topic id="three">
  <title>Topic Three</title>
</topic>

topic-four.dita:
<topic id="four">
  <title>Topic Four</title>
  <prolog>
    <titlealt title-role="navigation">Topic Four (Topic navigation title)</titlealt>
  </prolog>
</topic>
```

The resulting navigation structure would be as follows:

1.  **Topic One** - The navigation title is pulled from the title of the topic, since neither the map nor the topic specifies a navigation or linking alternative title.
2.  **Topic Two \(Map navigation title\)** - The navigation title comes from the map, as its navigation title takes precedence over that in the topic.
3.  **Topic Three \(Map linking title\)** - The navigation title comes from the linking alternative title in the map, which serves as the fallback when no navigation alternative title is provided in either the map or the topic.
4.  **Topic Four \(Topic navigation title\)** - The navigation title comes from the topic. Even though the map specifies a `<titlealt>` with a role of linking, and normally maps take precedence, a linking alternative title is only used for navigation when there is no navigation alternative title available. In this case, the one from the topic is present, and is therefore used. To override the topic's navigation title in this case, the topic reference would have to explicitly provide a navigation alternative title. The linking title in the map still applies as the title used for links generated from the resource.

**Parent topic:**[Examples of alternative-title processing](../../archSpec/base/examples-alternative-title-processing.md)

