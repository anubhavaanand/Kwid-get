# Kwid-get

An Android app for building **KWGT Kustom Widgets** — either by hand through a
layer-based editor, or by describing the widget you want and letting Gemini design
it.

The app acts as a KWGT-compatible widget provider, so designs you build here can be
installed onto the home screen like any other KWGT widget.

## What it does

**AI design** — describe a widget in plain language; Gemini returns a `WidgetConfig`
JSON conforming to a strict schema (layers, text, fonts, colours, positions) that
the app renders directly.

**Layer-based editor** — a `WidgetEditorScreen` for manually composing widgets from
individual layers, persisted via `WidgetRepository`.

**KWGT formula engine** — `KustomFormulaParser` and `KwgtFormulaEngine` parse and
evaluate KWGT's `$gv()$`/`$tu()$`-style formula syntax, so generated and hand-built
widgets both support live formulas rather than static text.

**Widget rendering** — `WidgetBitmapRenderer` composes the layer stack into a bitmap
for the App Widget surface, consumed by `KwgtFreeWidgetProvider`.

**Presets** — `PresetWidgets` ships a set of starting designs.

## Tech stack

Kotlin · Jetpack Compose (Material 3) · Navigation Compose · ViewModel +
StateFlow · Room-style repository abstraction · OkHttp + Moshi · Gemini
(`gemini-3.5-flash` via `generativelanguage` v1beta) · Roborazzi for screenshot
tests · KSP · Gradle Kotlin DSL

The signing config reads `KEYSTORE_PATH` / `KEYSTORE_PASSWORD` / `KEY_PASSWORD`
from environment variables, so no keystore is committed.

## Status

An active prototype: the AI design path, formula engine and widget provider are
all implemented, and the package name (`com.aistudio.kustomwidgetfree`) reflects
that it fills the same role as AI Studio's KWGT tooling. No published release.
