# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] - 2026-12-11

### Added

- .NET 11 and .NET MAUI 11. The package targets both .NET 10 (MAUI 10.0.0 or later) and .NET 11 (MAUI 11.0.0 or
  later), on Android, iOS, Mac Catalyst and Windows. On .NET 11 the minimum versions are the ones .NET 11 itself
  requires: Android 7.0 (API 24) and Mac Catalyst 17.

## [0.2.0] - 2026-10-29

### Changed

- The pad has a natural size. Where its layout leaves the height open, as a `VerticalStackLayout`, a `ScrollView` or
  an `Auto` row does, it is 200 tall instead of 0, so it shows without `HeightRequest`; where the width is open, it is
  300 wide. It still fills a bounded space, and `HeightRequest`, `WidthRequest` and the minimum and maximum requests
  still win.

## [0.1.0] - 2026-10-18

The first release. Until 1.0 the API can still change between minor versions.

### Added

- `SignaturePadView`, a signature pad for Android, iOS, Mac Catalyst and Windows with touch, pen and mouse input.
- Ink whose width follows the speed of the stroke and the pressure of a pen. Every native input sample is used:
  Android's batched samples, iOS coalesced touches and Windows intermediate points. Far apart samples are joined by a
  curve, so fast strokes stay round.
- Undo, redo and clear as methods and as commands; `IsEmpty`, `CanUndo` and `CanRedo`; a placeholder and a signature
  line.
- `Signature`, a two-way bindable `SignatureData` with the strokes, their points, timing, pressure and input device.
- Export as PNG and JPEG (`ExportImageAsync`, `SignatureData.ToImageAsync`), as SVG (`ExportSvg`,
  `SignatureData.ToSvg`) and as versioned JSON that round-trips exactly (`ToJson`, `FromJson`).
- `StrokeStarted` and `StrokeCompleted` events and `StrokeCompletedCommand`.
- `DisplayStrokeColor`, which shows the ink on the pad in another color than the strokes keep, such as light ink on a
  dark pad in a dark theme while the signature and its exports stay dark ink.
- Drawing inside a `ScrollView` does not scroll it, the ink survives Shell tabs and navigation, and `IsEnabled` turns
  input off.

[0.3.0]: https://github.com/MykhailoDav/Plugin.Maui.SignaturePad/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/MykhailoDav/Plugin.Maui.SignaturePad/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/MykhailoDav/Plugin.Maui.SignaturePad/releases/tag/v0.1.0
