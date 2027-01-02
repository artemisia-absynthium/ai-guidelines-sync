---
paths:
  - "**/*.swift"
  - "**/*.xcstrings"
---

# Localized strings on Apple platforms

Which API gives each form that `workflow/localized-strings.md` asks for. Dates are in `dates.md`.

| Need | Use |
|---|---|
| Plural forms | String Catalog, **Vary by Plural**; Xcode adds the categories each language needs |
| Different text per device | String Catalog, **Vary by Device** |
| Agreement in gender or number with a word in the string | Automatic grammar agreement, through the `inflect` attribute (iOS 15, macOS 12) |
| Agreement with a person or a term outside the string | `InflectionConcept`, with the `agreeWithConcept` attribute (iOS 17, macOS 14) |
| Byte counts | `ByteCountFormatStyle`, `.formatted(.byteCount(style:))`; a digit for zero comes from its own option, `spellsOutZero: false` |
| A label that must fit | `.lineLimit(_:)` with `.minimumScaleFactor(_:)` |

- Automatic agreement does not cover every language. Check with `InflectionRule.canInflect(language:)`;
  where it returns false, write the forms out.
- "Zero kB" is the format style's own output: `spellsOutZero` is `true` unless set. The digit is
  asked of the style, never written as a string by hand.

```swift
// ✅ "items" varies by plural in the String Catalog
Text("\(items.count) items")
    .lineLimit(1)
    .minimumScaleFactor(0.7)

// ✅ "0 bytes", from the format style
Text(byteCount.formatted(.byteCount(style: .file, spellsOutZero: false)))

// ❌
Text("\(items.count) item(s)")
Text(byteCount == 0 ? "0 KB" : byteCount.formatted(.byteCount(style: .file)))
```

Sources, read 2027-01-01 on developer.apple.com/documentation: "Localizing and varying text with a
string catalog", `InflectionRule`, `InflectionConcept`, `AgreementConceptAttribute`,
`ByteCountFormatStyle` and its `spellsOutZero`, `lineLimit(_:)`, `minimumScaleFactor(_:)`.
