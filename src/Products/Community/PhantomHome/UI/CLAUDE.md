# UI: Qt client and tray

| Folder | Role |
|---|---|
| `Client/` | `ShadowStrikePhantomUI.exe`: `main.cpp`, view models, QML |
| `Client/IPC/PipeClient` | one thread does all pipe I/O; callbacks are marshalled to the Qt thread |
| `Client/ViewModels/` | one `QObject` per page or list, set as QML context properties in `main.cpp` |
| `Client/qml/` | `Main.qml`, `Pages/`, `Components/`, `Theming/Theme.qml`, `Accessibility/` |
| `Client/translations/` | 8 locales (`.ts`), compiled by custom build steps |
| `IPC/Messages` | frame header and JSON helpers, client side only |
| `Shared/ModuleCatalog` | module metadata for UI and service: title key, icon, category, modes |
| `Tray/` | `ShadowStrikePhantomTray.exe`, plain Win32 with no Qt; own small pipe client |
| `I18n/`, `Accessibility/`, `PerfBudget/` | translator, high contrast, start-up budget |

- The UI has no privileges and makes no security decisions. Everything goes through the service pipe
  (`src/PhantomCore/Service/CLAUDE.md` has the protocol).
- `Client/WiringStub.cpp` defines an empty `EnsureAllModulesWired()` because the UI links PhantomCoreLib
  without hosting modules. `tests/link_seams.cpp` does the same.
- New QML files go into `qml.qrc` and the folder's `qmldir`; new strings into all `.ts` files.
- Read `Client/qml/Accessibility/_HOWTO_A11Y.qml` before writing a control: role, name, focus ring.
- Show failures the service reports. `test_quarantine_page_reports_failures.py` is an example.
- Settings: `SettingsPage.qml`, then `SettingsViewModel`, then `UpdateConfig`, then a change callback.
