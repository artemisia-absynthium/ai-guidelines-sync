---
paths:
  - "**/*.kt"
  - "**/res/values*/*.xml"
---

# Localized strings on Android

Which API gives each form that `workflow/localized-strings.md` asks for.

| Need | Use |
|---|---|
| Plural forms | `<plurals>`, read with `pluralStringResource()` or `getQuantityString()` |
| Agreement with the gender of a noun or of someone talked about | ICU `select`, through `android.icu.text.MessageFormat` (API 24) |
| Agreement with the gender of the user addressed | Grammatical Inflection API: `values-<lang>-feminine`, `-masculine`, `-neuter` (Android 14), neutral phrasing in the default file |
| File sizes | `android.text.format.Formatter.formatFileSize()` |
| A label that must fit, Compose | `autoSize = TextAutoSize.StepBased(…)` with `maxLines`, on `BasicText` (Compose Foundation 1.8) or Material 3's `Text` (Material 3 1.4) |
| A label that must fit, Views | `autoSizeTextType="uniform"` with a minimum size (API 26; `TextViewCompat` below) |

- Keep `%d` in the `one` form: in some languages `one` also covers 21 or 101.
- `<plurals>` is only for plurals. A special text for zero is an `if` in code, because many languages
  ignore the `zero` form.
- An autosized `TextView` does not use `wrap_content`; Android's guide warns of unexpected results.

```xml
<!-- ✅ -->
<plurals name="seconds_left">
    <item quantity="one">%d second left</item>
    <item quantity="other">%d seconds left</item>
</plurals>

<!-- ❌ -->
<string name="seconds_left">%d second/s left</string>
```

Sources, read 2027-01-01 on developer.android.com: "String resources", "Personalize your app's UI
with grammatical gender", "App resources overview" (the gender qualifiers), "Autosize TextViews",
the references for `MessageFormat`, `Formatter` and `TextAutoSize`, and the Compose Foundation and
Material 3 release notes.
