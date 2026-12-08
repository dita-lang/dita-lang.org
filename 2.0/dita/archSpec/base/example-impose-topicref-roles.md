---
author: OASIS DITA Technical Committee
---

# Example: How `<topicref>` roles are imposed on referenced maps

In this scenario, a specialized `<topicref>` element references content in another map.

Consider the scenario of a `<chapter>` element references a DITA map. This sample makes use of the Bookmap specialization from the DITA Technical Content specification:

```
<bookmap>
  <booktitle>
    <mainbooktitle>Quick start guide for your flying car</mainbooktitle>
  </booktitle>  
  <chapter href="safetywarnings.ditamap" format="ditamap"/>
  <!-- ... additional chapters, appedices, back matter ... -->
</bookmap>
```

This scenario could take several forms depending on what is in the referenced map `safetywarnings.ditamap`:

-   **Referenced map contains a single top-level `<topicref>` element**

    The entire branch functions as if it were included in the bookmap. The "chapter" role is imposed on the branch, with the result that the top-level `<topicref>` element is processed as if it were the `<chapter>` element.

-   **Referenced map contains multiple top-level `<topicref>` elements**

    The "chapter" role is imposed on each top-level element in the referenced map. Each top-level `<topicref>` element is processed as if it were a `<chapter>` element.

-   **Referenced map contains a single `<appendix>` element**

    The "chapter" role is imposed on the `<appendix>` element, which is processed as if it were a `<chapter>` element.

-   **Referenced map contains a single `<part>` element, with nested `<chapter>` elements**

    The "chapter" role is imposed on the `<part>` element, which is processed as if it were a `<chapter>` element. Nested `<chapter>` elements might not be understandable by processors, which can treat this as an error or recover as they are able.


Another scenario could arise if the `<chapter>` element references a branch rather than an entire map, such as with the following map:

```
<bookmap>
  <!-- Title -->
  <chapter href="safetywarnings.ditamap#safetybranch" format="ditamap"/>
  <!-- ... additional chapters, appedices, back matter ... -->
</bookmap>
```

In that case, the "chapter" role is imposed on the referenced `<topicref>` element with `id="safetybranch"`, which is processed as if it were a `<chapter>` element.

**Parent topic:**[Examples of DITA maps](../../archSpec/base/example-ditamaps.md)

