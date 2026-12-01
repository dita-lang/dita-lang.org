---
author: [OASIS DITA Technical Committee, OASIS DITA Technical Committee]
---

# `<subjectHead>`

The `<subjectHead>` element provides a heading for a group of subjects, for use if the subject scheme is rendered and displayed.

## Usage information

The heading provided by the `<subjectHead>` element might be displayed when a subject scheme is rendered to let users select subjects as part of a faceted browsing experience.

The `<subjectHead>` element does not reference a resource. It also cannot specify either the `@keys` or `@keyref` attribute, so it does not define any controlled values.

## Specialization hierarchy

The `<subjectHead>` element is specialized from `<topicref>`. It is defined in the subject scheme module.

## Content model

[`<subjectHeadMeta>`](../content-models/../base/subjectHeadMeta.md)?, \([`<data>`](../content-models/../base/data.md) \| [`<subjectdef>`](../content-models/../base/subjectdef.md) \| [`<subjectHead>`](../content-models/../base/subjectHead.md) \| [`<topicref>`](../content-models/../base/topicref.md)\)\*

Contained by

[`<subjectHead>`](../content-models/../base/subjectHead.md), [`<subjectScheme>`](../content-models/../base/subjectScheme.md), [`<subjectdef>`](../content-models/../base/subjectdef.md)

In order

1.  Optional [`<subjectHeadMeta>`](../content-models/../base/subjectHeadMeta.md)
2.  Zero or more of the following
    -   [`<data>`](../content-models/../base/data.md)
    -   [`<subjectHead>`](../content-models/../base/subjectHead.md)
    -   [`<subjectdef>`](../content-models/../base/subjectdef.md)
    -   [`<topicref>`](../content-models/../base/topicref.md)

Contained by

-   [`<subjectHead>`](../content-models/../base/subjectHead.md)
-   [`<subjectScheme>`](../content-models/../base/subjectScheme.md)
-   [`<subjectdef>`](../content-models/../base/subjectdef.md)

## Inheritance

- map/topicref subjectScheme/subjectHead

The `<subjectHead>` element is specialized from [`<topicref>`](../content-models/../base/topicref.md). It is defined in the subjectScheme module.

## Attributes

The following attributes are available on this element: [universal attributes](../../common/../langRef/attributes/universalAttributes.md), [`@collection-type`](../attributes/commonAttributes.md#attr-collection-type), [`@linking`](../attributes/commonAttributes.md#attr-linking), [`@processing-role`](../attributes/commonAttributes.md#attr-processing-role), and [`@toc`](../attributes/commonAttributes.md#attr-toc).

For this element, the following considerations apply:

-   The `@collection-type` attribute has an expected processing default value of unordered, although this value is not defaulted in the grammar files. This element limits the available values for `@collection-type` to unordered, sequence, and -dita-use-conref-target.
-   The `@linking` attribute has a default value of normal, and no other values are valid.

The following attributes are available on this element: [universal attributes](../../common/../langRef/attributes/universalAttributes.md) and the attributes defined below.

-   **`@collection-type` \(common map attributes\)**

    Specifies how topic references or linked resources within the current element relate to each other. The processing default is unordered, although no default is specified in the OASIS-provided grammar files. The following values are valid:

    -   **unordered**

        Indicates that the order of the child topics or linked resources is not significant.

    -   **sequence**

        Indicates that the order of the child topics or linked resources is significant. Output processors will typically link between them in order.

    -   **choice**

        Indicates that one of the children should be selected.

    -   **family**

        Indicates a tight grouping in which each of the referenced topics or linked resources not only relates to the current topic but also relates to each other.

        For additional information on how to manage linking with `@collection-type` in maps, see [Controlling link relationships with collection-type and linking](../../archSpec/base/controlling-linking-with-attributes.md).

    The `@collection-type` attribute has an expected processing default value of unordered, although this value is not defaulted in the grammar files. This element limits the available values for `@collection-type` to unordered, sequence, and -dita-use-conref-target.

-   **`@linking` \(common map attributes\)**

    Specifies linking characteristics of a topic specific to the location of this reference in a map. If the value is not specified locally, the value might cascade from another element in the map \(for cascade rules, see [Cascading of metadata attributes in a DITA map](../../common/../archSpec/base/cascading-in-a-ditamap.md#)\). The following values are valid:

    -   **none**

        The referenced topic is ignored for the puposes of calculating links.

    -   **normal**

        The referenced topic can be linked to and can link to other topics.

    -   **sourceonly**

        The referenced topic will link to other topics, but links should not be generated to this topic.

    -   **targetonly**

        The referenced topic will be linked to, but links should not be generated from this topic to others.

    -   **-dita-use-conref-target**

        See [Using the -dita-use-conref-target value](../../common/../archSpec/base/ditauseconreftarget.md) for more information.

    For additional information on how to manage linking with `@linking`, see [Controlling link relationships with collection-type and linking](../../archSpec/base/controlling-linking-with-attributes.md) and [`@linking`](../../archSpec/base/ditamap-attributes.md#linking) in the DITA Map attributes overview.

    The `@linking` attribute has a default value of normal, and no other values are valid.

-   **`@processing-role` \(common map attributes\)**

    Specifies whether the referenced resource is processed normally or treated as a resource that is only included in order to resolve references, such as key or content references. The following values are valid:

    -   **normal**

        Indicates that the resource is a readable part of the information set. It is included in navigation and search results. This is the default value for the `<topicref>` element.

    -   **resource-only**

        Indicates that the resource should be used only for processing purposes. It is not included in navigation or search results, nor is it rendered as a topic. This is the default value for the `<keydef>` element.

    -   **-dita-use-conref-target**

        See [Using the -dita-use-conref-target value](../../common/../archSpec/base/ditauseconreftarget.md) for more information.

    If no value is specified but the attribute is specified on a containing element within a map or within the related-links section, the value cascades from the closest containing element.

-   **`@toc` \(common map attributes\)**

    Specifies whether a topic appears in the table of contents \(TOC\) based on the current map context. If the value is not specified locally, the value might cascade from another element in the map \(for cascade rules, see [Cascading of metadata attributes in a DITA map](../../common/../archSpec/base/cascading-in-a-ditamap.md#)\). The following values are valid:

    -   **yes**

        The topic appears in a generated TOC.

    -   **no**

        The topic does not appear in a generated TOC.

    -   **-dita-use-conref-target**

        See [Using the -dita-use-conref-target value](../../archSpec/base/ditauseconreftarget.md) for more information.


## Example

In the following code sample, the `<subjectHead>` elements define two groupings of subjects and associate labels.

```
<subjectScheme toc="yes" search="no">
  <subjectdef keys="hobbies">
    <subjectdef keys="fiber-arts">
      <subjectHead>
        <subjectHeadMeta>
          <navtitle>Fiber arts</navtitle>
        </subjectHeadMeta>
        <subjectdef keys="knitting" href="knitting.dita"/>
        <subjectdef keys="quilting" href="quilting.dita"/>
        <subjectdef keys="sewing" href="sewing.dita"/>
      </subjectHead>
    </subjectdef>
    <subjectdef keys="woodworking">
      <subjectHead>
        <subjectHeadMeta>
          <navtitle>Woodworking</navtitle>
        </subjectHeadMeta>
        <subjectdef keys="scroll-sawing" href="scroll-sawing.dita"/>
        <subjectdef keys="whittling" href="whittling.dita"/>
        <subjectdef keys="wood-turning" href="woodturning.dita"/>
      </subjectHead>
    </subjectdef>
  </subjectdef>
</subjectScheme>
```

**Parent topic:**[Subject scheme elements](../../langRef/containers/subjectScheme.md)

