---
author: [OASIS DITA Technical Committee, OASIS DITA Technical Committee]
---

# Processing alternative titles

Alternative titles can be specified in topics, maps, and key definitions. Title roles, precedence, and fallback rules determine which title is used in each context.

## Title roles

The roles of an alternative title are specified by the `@title-role` attribute. Multiple roles can be specified, separated by white space. An alternative title specifies at least one role. Other tokens for the `@title-role` attribute can be defined for specific purposes.

The processing of an alternative title depends on its roles. The roles defined by the base DITA specification are `linking`, `navigation`, `search`, `subtitle`, and `hint`. The meanings of these roles and the processing expectations for unrecognized roles are defined in [titlealt](../../langRef/base/titlealt.md).

The base DITA vocabulary contains an alternative titles domain with convenience elements that are equivalent to `<titlealt>` elements with the `@title-role` attribute set to a particular role. Processors apply the same rules to these convenience elements and other specializations of `<titlealt>`.

Some roles might not be meaningful in certain contexts. For example, a navigation title is not meaningful in the context of a `<topicgroup>` element, since the element is not part of the navigation structure of a publication. See [topicgroup](../../langRef/base/topicgroup.md) for more information about titles in that element.

## Resolving alternative titles through key references

When a topic reference uses the `@keyref` attribute, processors resolve the key reference before combining the alternative titles from the topic reference with those in the referenced topic. For information about resolving intermediate key references and combining metadata, see [Processing key references on topicref elements](processing-keyref-on-topicref.md).

Alternative titles specified directly on the key-referencing element come before those supplied by the key definition. In cases where only a single alternative title of a given role can be used, the first takes precedence. A title supplied by the key definition remains available for any roles that are not overridden by locally specified titles.

## Combining map and topic alternative titles

When used in the `<topicmeta>` of a root `<map>` element, an alternative title applies to the map itself. When used inside a `<topicref>` element, an alternative title applies to the resource that is referenced by the `<topicref>` element.

When the referenced resource is a DITA topic, any alternative titles from the `<topicref>` element are merged with those authored directly in the topic. Alternative titles from the topic reference take higher priority for the same role. When an alternative title in the topic specifies additional roles that are not overridden by the map, those roles are preserved.

The merged alternative titles apply to the particular occurrence of the topic reference. Alternative titles do not cascade to child topic references, and alternative titles specified for a root map do not apply to all the topics referenced in the map. For information about how map metadata applies to topics, see [Reconciling topic and map metadata elements](reconciling-topic-and-map-metadata.md).

## Selecting titles by role

Processors select titles from the combined alternative titles according to the role needed for the current context. In cases where only a single alternative title of a given role can be used, the first alternative title that specifies that role takes precedence.

Selection is performed separately for each role. A single alternative title can specify multiple roles. If one of those roles is overridden by an earlier alternative title, the other roles remain available.

As described in [titlealt](../../langRef/base/titlealt.md), if no alternative title is available for the `navigation` or `search` role, the `linking` alternative title is used as the fallback.

An alternative title that explicitly specifies the required role takes precedence over a fallback title, even if the fallback title comes earlier in the combined alternative titles. exampleFor example, a navigation title in the topic takes precedence over a linking title in the map when determining a title for navigation.

**Parent topic:**[Alternative titles](../../archSpec/base/alternative-title-overview.md)

**Related information**  


[Using titles in maps and submaps](../../archSpec/base/title-usage-within-maps.md)

