# libQB

**English** | [日本語](README.ja.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/MinMax25/libQB/blob/master/LICENSE.txt)
[![.NET](https://img.shields.io/badge/.NET-10.0-blueviolet)](https://dotnet.microsoft.com/)
[![MahApps.Metro](https://img.shields.io/badge/MahApps.Metro-2.4.11-green)](https://github.com/MahApps/MahApps.Metro)
[![CommunityToolkit.Mvvm](https://img.shields.io/badge/MVVM%20Toolkit-8.4.2-orange)](https://github.com/CommunityToolkit/dotnet)

A shared UI and application infrastructure library for WPF applications in the QB series. It uses MahApps.Metro and CommunityToolkit.Mvvm to provide common services and WPF extensions independent of application-specific functionality.

The current package version is `2.0.0`, targeting `net10.0-windows7.0`.

## Upgrading to v2.0.0

Upgrading from v1.x.x to v2.0.0 includes breaking changes. Review the following before updating existing applications.

- Built-in resx files and resource classes under `libQB.Properties` have been removed.
- `LocalizationManager` no longer automatically registers libQB's ResourceManager. Register required resource managers in the consuming application using `RegisterResourceManager`.
- Common dialog and clear-button text is obtained from `DialogTextProvider`. Configure its delegates in the consuming application for localization.

Code directly referencing `libQB.Properties.Dialog`, `libQB.Properties.Menu`, `libQB.Properties.Hamburger`, or `libQB.Properties.Resources` in v1.x.x will no longer build unchanged. Migrate to application resx resources or implementations using `LocalizationManager` and `DialogTextProvider`.

`libQB.Enums.Languages` and `EnumDisplayTypeConverter` have also been removed. Manage language selection using `LanguageInfo`, `LanguagePack`, or a custom language model in the consuming application, and switch cultures with `LocalizationManager.SetCulture`. To display an enum's `DisplayAttribute.Name`, provide a converter that reads that attribute. Dialog text can be managed through `DialogTextProvider`.

`IDialogService.ShowSaveFileDialog` and `DialogService.ShowSaveFileDialog` now have a fourth argument, `suggestedFileName`. The signature is `(title, filter, path, suggestedFileName)`. Pass the fourth argument to specify a default filename.

## Features

- Common message dialogs based on MahApps.Metro
- Standard Windows file and folder selection dialogs
- Modal window service resolving ViewModels through DI
- Undo/redo history management and property change actions
- Localization infrastructure integrating ResourceManager and external resx language packs
- Generic TOML settings store
- WPF behaviors, attached properties, and value converters
- Attribute metadata expressing DI registration intent
- Common enum representing light and dark themes

The DI container, attribute scanning, navigation, and application-specific settings models are not included. Configure these in the consuming application.

## Requirements

- .NET SDK 10.0
- Windows environment supporting WPF

Main NuGet dependencies:

| Package | Version |
|---|---:|
| CommunityToolkit.Mvvm | 8.4.2 |
| MahApps.Metro | 2.4.11 |
| MahApps.Metro.IconPacks.FontAwesome | 6.2.1 |
| MahApps.Metro.IconPacks.Material | 6.2.1 |
| Tomlyn | 2.10.1 |

## Build

```powershell
dotnet restore libQB.sln
dotnet build libQB.sln
```

A NuGet package is also generated during the build.

## Documentation

- [Overview](docs/Overview.md)
- [Architecture](docs/Architecture.md)
- [Public type reference](docs/ClassReference.md)

## License

This project is provided under the MIT License. See [LICENSE.txt](https://github.com/MinMax25/libQB/blob/master/LICENSE.txt) for details.
