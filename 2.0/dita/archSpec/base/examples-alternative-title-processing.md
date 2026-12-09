---
author: OASIS DITA Technical Committee
---

# Examples of alternative-title processing

These examples illustrate how processors combine alternative titles from maps, topics, and key definitions, select titles by role, and apply fallback titles.

-   **[Example: Navigation titles and precedence](../../archSpec/base/example-navigation-titles-and-precedence.md)**  
Navigation titles specified in a map take precedence over navigation titles in referenced topics. Linking titles provide a fallback when no navigation title is available.
-   **[Example: Reconciling map and topic alternative titles](../../archSpec/base/example-reconciling-map-and-topic-alternative-titles.md)**  
Alternative titles from a topic reference take precedence over alternative titles in the referenced topic for the same role. Other roles specified by the topic are preserved.
-   **[Example: Key references and alternative titles](../../archSpec/base/example-key-references-and-alternative-titles.md)**  
Alternative titles specified directly on a key-referencing element take precedence over alternative titles supplied by the key definition for the same role.
-   **[Example: Custom title roles](../../archSpec/base/example-custom-title-roles.md)**  
A content architect can define specializations of the `<titlealt>` element with default title roles. These specializations enable authors to specify custom alternative titles without specifying roles explicitly on the `@title-role` attribute.

**Parent topic:**[Alternative titles](../../archSpec/base/alternative-title-overview.md)

