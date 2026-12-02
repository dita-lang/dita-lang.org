---
author: OASIS DITA Technical Committee
---

# DITA maps and their usage

DITA maps serve a variety of roles, both setting up navigation hierarchies and creating relationships between topics and resources. These relationships can be both explicit based on relationship tables and attributes within the map, and implicit based on how topic references are nested within the map.

-   **[How topicref elements establish hierarchies in a map](../../archSpec/base/topicref-creating-hierarchies.md)**  
 In a DITA map, `<topicref>` elements establish hierarchical relationships among referenced topics and can define ordered sequences that processors can use to derive navigation.
-   **[Creating a table of contents based on map hierarchy](../../archSpec/base/table-of-contents.md)**  
Processors can generate a table of contents \(TOC\) from a DITA map using its navigation hierarchy. These topic references in the hierarchy define a navigation tree.
-   **[How relationship tables establish linking relationships](../../archSpec/base/establishing-links-with-reltable.md)**  
 In a DITA map, relationship tables establish linking relationships among topic references by organizing `<topicref>` elements into rows, columns, and cells.
-   **[Controlling link relationships with collection-type and linking](../../archSpec/base/controlling-linking-with-attributes.md)**  
 In DITA maps, the `@collection-type` and `@linking` attributes can be used to modify default linking behavior and to make implied relationships explicit.
-   **[Using titles in maps and submaps](../../archSpec/base/title-usage-within-maps.md)**  
 Titles in DITA maps can serve different roles depending on where they are located. The `<titlealt>` element and the alternative-title domain also provide the ability to include a variety of different titles for additional purposes. This topic serves as a guide for how implementations generally treat titles when publishing DITA content.
-   **[Imposing roles when referencing a map](../../archSpec/base/impose-topicref-role.md)**  
When specialized `<topicref>` elements reference a map, they might imply a semantic role for the referenced content. The `@impose-role` attribute provides a mechanism to declare that such references impose their original role on referenced content.
-   **[Specialized convenience elements in the map group domain](../../archSpec/base/map-convenience-elements.md)**  
 DITA specialization can be used to create convenience elements that simplify authoring while preserving the processing behavior of existing base elements. Most of the elements in the map group domain are created for this purpose.
-   **[Examples of DITA maps](../../archSpec/base/example-ditamaps.md)**  
This section of the specification contains simple examples of DITA maps. The examples illustrate a few of the ways that DITA maps are used.

**Parent topic:**[Organizing DITA content with maps](../../archSpec/base/dita-maps.md)

