---
title: "Touch: screenY property"
short-title: screenY
slug: Web/API/Touch/screenY
page-type: web-api-instance-property
browser-compat: api.Touch.screenY
---

{{ APIRef("Touch Events") }}

Returns the Y coordinate of the touch point relative to the screen, not including any scroll offset.

## Value

A number.

The Y coordinate of the touch point relative to the top edge of the screen, in physical (screen) pixels.

`screenY` is not affected by page zoom: a touch at the same physical screen location reports the same value regardless of the zoom level. This differs from {{domxref("Touch.clientY")}} and {{domxref("Touch.pageY")}}, which are in CSS pixels: at a zoom level of `Z`, one CSS pixel corresponds to `Z` screen pixels, so the `screenY` value of a touch at a given layout position scales with the zoom level.

## Examples

The [Touch.screenX example](/en-US/docs/Web/API/Touch/screenX#examples) includes an example of this property's usage.

## Specifications

{{Specifications}}

## Browser compatibility

{{Compat}}
