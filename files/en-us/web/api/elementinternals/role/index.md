---
title: "ElementInternals: role property"
short-title: role
slug: Web/API/ElementInternals/role
page-type: web-api-instance-property
browser-compat: api.ElementInternals.role
---

{{APIRef("Web Components")}}

The **`role`** property of the {{domxref("ElementInternals")}} interface sets the element's default [WAI-ARIA role](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles). For example, a custom checkbox element might set `internals.role = "checkbox"` to provide default semantics. The property does not reflect the `role` attribute: the element's effective role is the `role` attribute if set, otherwise the default set through this property, otherwise the element's implicit ARIA role.

## Value

A string which contains an ARIA role. A full list of ARIA roles can be found on the [ARIA techniques page](/en-US/docs/Web/Accessibility/ARIA/Guides/Techniques).

## Specifications

{{Specifications}}

## Browser compatibility

{{Compat}}
