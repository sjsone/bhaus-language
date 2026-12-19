---
sidebar_position: 9
title: Enums
description: Define a closed set of named alternatives with ENUM and CASE.
---

# Enums

An enum describes a closed set of named alternatives.

```bhaus
ENUM Domain/OrderStatus:
    CASE pending
    CASE confirmed
    CASE cancelled

STRUCT Domain/Order:
    PUBLIC status: Domain/OrderStatus
```

Use `ENUM` followed by a contextual type name and `:`. Each member starts with `CASE` followed by an identifier. 

Case names should start lowercase. Declare at least one case and use a unique name for every case in that enum.
Cases are public. 
Enums do not declare methods or inherit from other types. 
Declaration order does not imply numeric values or ordering.

The enum is a type. Each case is an alternative of that type, not a separate type. 
Tools identify cases by their qualified names, such as `Domain/OrderStatus/pending`.

Use `?Domain/OrderStatus` when a value may be absent as there is no implicit default or empty case.
