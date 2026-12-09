---
author: OASIS DITA Technical Committee
---

# Example: Custom title roles

A content architect can define specializations of the `<titlealt>` element with default title roles. These specializations enable authors to specify custom alternative titles without specifying roles explicitly on the `@title-role` attribute.

In the following scenario, assume that a processor recognizes the custom roles window and breadcrumb.

In order to improve the authoring experience, a content architect creates a domain specialization that includes specialized `<titlealt>` elements called `<windowtitle>` and `<breadcrumbtitle>`. These elements specify default `@title-role` values of window and breadcrumb, respectively. This allows authors to create titles with the new roles without also setting an explicit `@title-role` attribute. Content using this domain would look like the following:

```
<topic id="topic167">
  <title>Doing the Thing in the Place where the Stuff Is</title>
  <prolog>
    <windowtitle>Doing Things</windowtitle>
    <breadcrumbtitle>Things</breadcrumbtitle>
  </prolog>
  <!-- ... -->
</topic>
```

The content architect could also incorporate this domain into their map document type shell, enabling map authors to override the values in topics. For example:

```
<topicref href="topic167.dita">
  <topicmeta>
    <breadcrumbtitle>Thing Doing</breadcrumbtitle>
  </topicmeta>
</topicref>
```

For the map reference shown above, “Thing Doing” takes precedence over “Things” for the breadcrumb role. The window title remains “Doing Things”.

**Parent topic:**[Examples of alternative-title processing](../../archSpec/base/examples-alternative-title-processing.md)

