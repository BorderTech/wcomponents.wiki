CollapsibleGroup is a grouping component for [[WCollapsible]] and [[WTabSet]]. The purpose of a CollapsibleGroup is to define those collapsible components which are to be controlled by a [[WCollapsibleToggle]]. Note though that a [[WTabSet]] can only be an effective member of a CollapsibleGroup if the [[WTabSet]] has [[`TabSetType.ACCORDION`|WTabSet#accordions]] and its [[`single` property|WTabSet#open-tabs]] is **not** `true`.

## Contents

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Why use CollapsibleGroup](#why-use-collapsiblegroup)
- [Creating a CollapsibleGroup](#creating-a-collapsiblegroup)
- [Associating a WCollapsibleToggle](#associating-a-wcollapsibletoggle)
- [Adding collapsible components](#adding-collapsible-components)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use CollapsibleGroup

CollapsibleGroup has one use: to allow a [[WCollapsibleToggle]] to control [[WCollapsible]] and / or [[WTabSet|WTabSet#wcollapsibletoggle]] components.

## Creating a CollapsibleGroup

CollapsibleGroup has a simple (default) constructor.

``` java
CollapsibleGroup group = new CollapsibleGroup();
```

## Associating a WCollapsibleToggle

A CollapsibleGroup is only useful if it is associated with a [[WCollapsibleToggle]]. If the UI does not use a [[WCollapsibleToggle]] there is no point having a CollapsibleGroup.

``` java
// A WCollapsibleToggle can be associated with a
// CollapsibleGroup during construction
WCollapsibleToggle toggle = new WCollapsibleToggle(group);

// alternately a WCollapsibleToggle can be associated with a group
group.setCollapsibleToggle(toggle);

// or even the other way around
toggle.setGroup(group);
```

## Adding collapsible components

A [[WCollapsible]] may be associated with a CollapsibleGroup during instantiation or by using a setter as demonstrated below. A [[WTabSet|WTabSet#wcollapsibletoggle]] may only be associated with a CollapsibleGroup using the setter.

``` java
// A WCollapsible may be added to the group using a constructor:
WCollapsible collapsible = new WCollapsible(collapsibleContent,
    label, mode, group);

// or an existing WCollapsible may be added to a group
// given WCollapsible collapsible2
collapsible2.setGroup(group);

// WTabSet can also be added to a CollapsibleGroup
// given WTabSet accordion
accordion.setGroup(group);
```

## Related components

- [[WCollapsible]]
- [[WCollapsibleToggle]]
- [[WTabSet]]

## Further information

- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/CollapsibleGroup.html);
- [[List of WComponents]].
