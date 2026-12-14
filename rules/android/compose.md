---
paths:
  - "**/*.kt"
---

# Jetpack Compose Conventions

## State management

Model UI state as a sealed interface, one per feature flow. Expose it from the ViewModel as `StateFlow`:

```kotlin
sealed interface MyFeatureState {
    data object Idle : MyFeatureState
    data object Loading : MyFeatureState
    data class Success(val data: MyData) : MyFeatureState
    data class Error(val message: String) : MyFeatureState
}

class MyFeatureViewModel : ViewModel() {
    private val _state = MutableStateFlow<MyFeatureState>(MyFeatureState.Idle)
    val state: StateFlow<MyFeatureState> = _state.asStateFlow()
}
```

Never use `LiveData` for state exposed to Compose UI.

## Lifecycle-aware collection

Always collect `StateFlow` and `Flow` in the UI layer with `collectAsStateWithLifecycle()`, never `collectAsState()`. The lifecycle-aware variant stops collecting when the UI is not visible, preventing unnecessary work and memory pressure.

```kotlin
// Correct
val state by viewModel.state.collectAsStateWithLifecycle()

// Wrong — leaks collection when composable is not visible
val state by viewModel.state.collectAsState()
```

`collectAsStateWithLifecycle` requires `androidx.lifecycle:lifecycle-runtime-compose`.

## Call formatting

Every Composable call with more than one argument uses one argument per line, with a trailing comma on the last argument:

```kotlin
// Correct
Text(
    text = "Hello",
    style = MaterialTheme.typography.bodyMedium,
    color = MaterialTheme.colorScheme.onSurface,
    maxLines = 2,
)

// Wrong — never collapse onto one line
Text(text = "Hello", style = MaterialTheme.typography.bodyMedium, color = MaterialTheme.colorScheme.onSurface)
```

This applies to all Composable invocations, regardless of total line length.

## Icons are Material Symbols drawables, not the icons libraries

Never add or use `androidx.compose.material:material-icons-core` or `material-icons-extended`
(`Icons.Filled.*`, `Icons.Outlined.*`, `Icons.AutoMirrored.*`). Google's reference for the
package says it "is no longer recommended for displaying Material Icons in Compose", that
updates have stopped, and that it "has been removed from the latest Material 3 library release".
Download each icon's vector drawable from the Android tab on fonts.google.com/icons (Material
Symbols, Apache 2.0) into `res/drawable`, and draw it with `painterResource`:

```kotlin
// Correct
Icon(
    painter = painterResource(R.drawable.ic_close),
    contentDescription = stringResource(R.string.close),
)

// Wrong — a library Google no longer updates
Icon(
    imageVector = Icons.Filled.Close,
    contentDescription = stringResource(R.string.close),
)
```

A drawable for a directional icon (back arrow, volume) sets `android:autoMirrored="true"`, which
the `AutoMirrored` variants used to provide. The fill colour in the downloaded file does not
matter: `Icon` tints it.

Material Symbols ships no animated icons: the Symbols guide offers vector drawables only, and
animation through the font's fill axis, which a drawable lacks. An icon that animates to show an
ongoing state is drawn in Compose, each moving part its own path driven by an infinite transition.

Source: developer.android.com, `androidx.compose.material.icons` package summary;
developers.google.com/fonts/docs/material_symbols.

## UI state coverage order

The cross-stack rule (`rules/workflow/ui-state.md`) governs: error and empty states are implemented before the happy path, and a screen is not shippable without them. Compose-specific addition: never leave an unhandled `else` branch in a `when` on a sealed state interface — handle every branch explicitly so a new state is a compile error, not a blank screen.
