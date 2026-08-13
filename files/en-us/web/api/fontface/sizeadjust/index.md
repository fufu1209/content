---
title: "FontFace: sizeAdjust property"
short-title: sizeAdjust
slug: Web/API/FontFace/sizeAdjust
page-type: web-api-instance-property
browser-compat: api.FontFace.sizeAdjust
---

{{APIRef("CSS Font Loading API")}}{{AvailableInWorkers}}

The **`sizeAdjust`** property of the {{domxref("FontFace")}} interface returns and sets a multiplier for the glyph outlines and metrics associated with the font, making it easier to harmonize the designs of various fonts when rendered at the same {{cssxref("font-size")}}.

This property is equivalent to the {{cssxref("@font-face/size-adjust")}} descriptor of {{cssxref("@font-face")}}.

## Value

A string containing a percentage value, or `null` if the descriptor is not set.

This property accepts the same values as the {{cssxref("@font-face/size-adjust")}} descriptor.

## Examples

```js
let fontFace = new FontFace(
  "Roboto",
  'url("https://fonts.example.com/roboto.woff2")',
  { sizeAdjust: "105%" },
);
console.log(fontFace.sizeAdjust); // 105%
fontFace.sizeAdjust = "90%";
console.log(fontFace.sizeAdjust); // '90%'
```

## Specifications

{{Specifications}}

## Browser compatibility

{{Compat}}

## See also

- {{cssxref("@font-face/size-adjust")}}
- {{domxref("FontFace.ascentOverride")}}
- {{domxref("FontFace.descentOverride")}}
- {{domxref("FontFace.lineGapOverride")}}
