# HookNext

[中文](README.md) | **English**

### [Website and user guide · hooknext.me](https://hooknext.me/en)

[Download](https://github.com/littleWhiteDuck/HookNextHome/releases) · [First Hook](https://hooknext.me/en/docs/getting-started/first-hook) · [Roadmap](https://hooknext.me/en/docs/roadmap)

HookNext helps you configure Hooks and analyze runtime records for Android apps. Create rules, change arguments and return values, or observe app behavior without writing code.

Configure on your phone, read comfortably on a larger screen in landscape, or manage configs and records in a browser on your local network. This repository provides the project introduction and basic tutorials, not the Android app source.

## Features

| What you want to do | What HookNext offers |
| --- | --- |
| Configure app behavior | Change return values, arguments, and fields; apply conditions |
| Observe runtime behavior | Record method calls and enable algorithm, UI, clipboard, file, and other extensions |
| Read and organize records | Browse categories, fold duplicates, search, filter, mark, and export |
| Find target members | Browse DEX classes, methods, and fields; import member signatures |
| Back up and migrate | Back up, restore, import, and share configs; migrate SimpleHook custom configs |
| Continue on a larger screen | Landscape panes, Web tabs, extension popovers, and floating record windows |
| Connect other tools | Use compatible MCP clients and export Frida scripts |

## Screenshots

Actual screens from the current version, using only HookTest test data. Phones are shown in portrait and larger screens in landscape. Main screens with a bottom bar use the floating liquid glass style. Select a thumbnail to open the original image. Captures use the Chinese interface.

<div align="center">
<table>
<tr>
<td align="center"><a href="screenshots/phone-home.webp"><img src="screenshots/phone-home.webp" alt="Config management" width="200"></a><br><strong>Config management</strong><br><sub>Manage target apps, switches, and common actions</sub></td>
<td align="center"><a href="screenshots/phone-editor.webp"><img src="screenshots/phone-editor.webp" alt="Hook editor" width="200"></a><br><strong>Hook editor</strong><br><sub>Choose a mode and enter methods, arguments, and values</sub></td>
</tr>
<tr>
<td align="center"><a href="screenshots/phone-extension.webp"><img src="screenshots/phone-extension.webp" alt="Extensions" width="200"></a><br><strong>Extensions</strong><br><sub>Enable the recording and observation options you need</sub></td>
<td align="center"><a href="screenshots/phone-record.webp"><img src="screenshots/phone-record.webp" alt="Record card details" width="200"></a><br><strong>Record card details</strong><br><sub>Read input, output, and call information in sections</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><a href="screenshots/landscape-home.webp"><img src="screenshots/landscape-home.webp" alt="Landscape config management" width="520"></a><br><strong>Landscape config management</strong><br><sub>A floating liquid glass bottom bar with side-by-side editing</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><a href="screenshots/landscape-records.webp"><img src="screenshots/landscape-records.webp" alt="Landscape record reading" width="520"></a><br><strong>Landscape record reading</strong><br><sub>Keep the list and details visible to search and compare</sub></td>
</tr>
</table>
</div>

<details>
<summary>Record folding and statistics</summary>

<div align="center">
<table>
<tr>
<td align="center"><a href="screenshots/landscape-record-folding.webp"><img src="screenshots/landscape-record-folding.webp" alt="Fold duplicate records" width="520"></a><br><strong>Fold duplicate records</strong><br><sub>See occurrence counts and expand each entry to inspect its time and status</sub></td>
</tr>
<tr>
<td align="center"><a href="screenshots/landscape-record-statistics.webp"><img src="screenshots/landscape-record-statistics.webp" alt="Record statistics" width="520"></a><br><strong>Record statistics</strong><br><sub>Review totals, type and app distributions, and retention settings</sub></td>
</tr>
</table>
</div>

</details>

<details>
<summary>Long-press actions, settings, and interface scale</summary>

<div align="center">
<table>
<tr>
<td align="center"><a href="screenshots/phone-home-actions.webp"><img src="screenshots/phone-home-actions.webp" alt="Long-press app actions" width="200"></a><br><strong>Long-press app actions</strong><br><sub>Launch, view app info, reorder, and manage configs; restart and force stop require a privileged mode</sub></td>
<td align="center"><a href="screenshots/phone-record-summary.webp"><img src="screenshots/phone-record-summary.webp" alt="Summary by type" width="200"></a><br><strong>Summary by type</strong><br><sub>Choose a category to browse its records</sub></td>
</tr>
<tr>
<td align="center"><a href="screenshots/phone-settings.webp"><img src="screenshots/phone-settings.webp" alt="Settings" width="200"></a><br><strong>Settings</strong><br><sub>Choose a work mode and open appearance, backup, and remote access settings</sub></td>
<td align="center"><a href="screenshots/phone-appearance.webp"><img src="screenshots/phone-appearance.webp" alt="Interface scale" width="200"></a><br><strong>Interface scale</strong><br><sub>Adjust the size for your device and reading preferences; shown at 90%</sub></td>
</tr>
</table>
</div>

</details>

<details>
<summary>Web workbench, extension popovers, and floating windows</summary>

<div align="center">
<table>
<tr>
<td align="center"><a href="screenshots/web-workbench.webp"><img src="screenshots/web-workbench.webp" alt="Web workbench" width="520"></a><br><strong>Web workbench</strong><br><sub>Manage HookTest configs in browser tabs</sub></td>
</tr>
<tr>
<td align="center"><a href="screenshots/web-extension-popover.webp"><img src="screenshots/web-extension-popover.webp" alt="Extension settings popover" width="520"></a><br><strong>Extension settings popover</strong><br><sub>Expand related options in place, then save the config</sub></td>
</tr>
<tr>
<td align="center"><a href="screenshots/web-record-windows.webp"><img src="screenshots/web-record-windows.webp" alt="Floating record windows" width="520"></a><br><strong>Floating record windows</strong><br><sub>Keep the list visible while comparing a full record with its input and output</sub></td>
</tr>
</table>
</div>

</details>

## Tutorial navigation

- [Install and activate](#install-and-activate)
- [Run a first test with HookTest](#run-a-first-test-with-hooktest)
- [Configure custom Hooks](#configure-custom-hooks)
- [Configure extensions](#configure-extensions)
- [Read and manage records](#read-and-manage-records)
- [DEX browser and signature import](#dex-browser-and-signature-import)
- [Back up, share, and migrate](#back-up-share-and-migrate)
- [Web workbench and MCP](#web-workbench-and-mcp)
- [Appearance and interface scale](#appearance-and-interface-scale)
- [FAQ](#faq)

## Install and activate

HookNext supports Android 8.0 or later. Hook execution requires a compatible Xposed environment, such as LSPosed.

1. Download an APK from this repository's [Releases](https://github.com/littleWhiteDuck/HookNextHome/releases) and install it.
2. Enable HookNext in your framework manager and include your test app in its module scope.
3. When first enabling the module, follow the framework manager's restart prompts.
4. Open HookNext, select a suitable work mode, and complete authorization.

| Mode | What you need |
| --- | --- |
| Root | Working Root access, granted to HookNext |
| Shizuku | Shizuku running and HookNext authorized |
| Normal | Required directory access granted when prompted; Android restrictions apply |

Work mode controls file access and does not replace the Xposed framework. Some frameworks let HookNext request scope additions, possibly with your approval. Otherwise, set scope manually.

Install a newer APK to update, or check in Settings → About. Back up first and fully restart target apps afterward.

[Full guide: requirements](https://hooknext.me/en/docs/getting-started/requirements) · [Download and install](https://hooknext.me/en/docs/getting-started/download) · [Work modes](https://hooknext.me/en/docs/configuration/modes)

## Run a first test with HookTest

Start with a read-only recording rule. Install and open HookTest, confirm package `me.duck.hooktest`, and include it in HookNext's module scope.

1. Open Add on HookNext Home and choose HookTest, or open its card if already listed.
2. Add a Hook with the values below.
3. Enable the rule, save the app config, check that writing succeeded, and enable the app switch on Home.
4. Fully close and reopen HookTest. Its Home basic Hook checks call this method.
5. Return to HookNext Records, refresh, find HookTest by app, and open the return-value record.

| Field | Value |
| --- | --- |
| Hook mode | Record return value |
| Class name | `me.duck.hooktest.MainActivity` |
| Method name | `getReturnValue` |
| Parameter types | Leave empty (no arguments) |

With only this recording rule enabled, the result is `defaultValue` or “默认的返回值”, depending on HookTest's interface language. If other test configs are present, first disable rules that replace this method's return value. Use the DEX browser to confirm the member if your HookTest version differs.

**Check the save result:** “saved but not written to the config file” means your edits are retained. Check work mode and authorization, retry synchronization, then fully restart the target after writing succeeds.

[Full guide: first HookTest test](https://hooknext.me/en/docs/getting-started/first-hook)

## Configure custom Hooks

Confirm the target member and actual data before choosing an operation. Long-press an app card for common actions; restart and force stop require a suitable privileged work mode.

| Goal | Modes to choose |
| --- | --- |
| Observe a method call | Record return value, arguments, or both |
| Adjust method behavior | Change return value or arguments |
| Skip the original method | Break execution (returns `null`; confirm the target can accept it) |
| Change fields | Set static or instance field values |
| Observe fields | Record static or instance field values |

### From recording to replacement

Once the recording example works, try a return-value rule in HookTest. Use the same class, method, and empty parameter list, choose the return-value replacement mode, set value type to `STRING`, and enter `HookNext demo`. Save, verify writing, fully restart HookTest, and inspect the matching check.

Return-value replacement can skip the original method and affect behavior. Use this example only in a test app. Disable the rule afterward to resume recording or test other scenarios.

### When filling a rule

- Match the real class, method, argument count, and argument types, especially overloads.
- For argument replacement, choose the correct position and a compatible value type.
- Choose explicit types for strings, booleans, numbers, `null`, and JSON data instead of relying on text alone.
- Instance fields must be bound to an object's method or constructor. Choose before or after execution as needed.
- Use argument or return-value conditions to narrow matches. Start with equality and check the actual values in Records.
- Ordering comparisons use strings and must not be treated as numeric ranges. Wildcards also broaden matches; begin with exact members.

[Full guide: create a rule](https://hooknext.me/en/docs/custom-hook/create) · [Hook modes](https://hooknext.me/en/docs/custom-hook/modes) · [Conditions](https://hooknext.me/en/docs/custom-hook/conditions) · [JSON data](https://hooknext.me/en/docs/custom-hook/json-data)

## Configure extensions

Extensions provide common observation and adjustment options without entering individual method names.

1. Add HookTest or another authorized test app on the Extensions page.
2. Enable the app's extension switch and the specific features you need. Sub-options alone do not work with the main switch off.
3. Expand sub-settings to choose stack traces, Base64, Hex, and size limits as needed.
4. Save, check writing, fully restart the target, run one test, then refresh Records.

| Common category | Purpose |
| --- | --- |
| Algorithms | Inspect input and output for Base64, digests, HMAC, and encryption |
| UI | Observe Toasts, dialogs, popups, and click information |
| Data | Observe JSON, clipboard, file, Intent, and related operations |
| Other adjustments | Choose signature, WebView, and related options for your test |

Enable only one or two options initially and confirm the result before expanding. App implementations differ, so extensions cannot cover every call.

[Full guide: extensions](https://hooknext.me/en/docs/extensions) · [Recording options and sub-settings](https://hooknext.me/en/docs/extensions/settings)

## Read and manage records

Target apps generate records; refresh in HookNext to import and read them. For one test:

1. Browse by app or type, then narrow the list with keywords, read status, or marks.
2. Open a record and use card view to inspect input, output, time, and related call information.
3. Enable Fold duplicate records in list display options to see counts and expand individual occurrences.
4. Mark important content, select the export scope you need, and save readable text or JSON.
5. Use the record menu to clean up. Manual deletion provides an undo action in the interface.

Folding changes display without discarding repeated records. Each occurrence keeps its own time, read status, and marks. Deleting local records does not stop the target app from producing new ones.

Record statistics is a separate view showing totals, deduplicated groups, unread and marked counts, type and app distributions, and retention settings. It differs from the Records page's summary by type.

[Full guide: records](https://hooknext.me/en/docs/records) · [Export records](https://hooknext.me/en/docs/records/export)

## DEX browser and signature import

Open the DEX browser in the editor and choose an installed app or an APK, APKS, or DEX file. Browse packages and classes, check methods, fields, arguments, and types, then bring a member back to the editor.

You can also paste a member signature. Check the recognized values before applying it to a rule. A signature helps locate a member but does not guarantee a match; verify it again after an app update.

[Full guide: DEX browser](https://hooknext.me/en/docs/configuration/backup#dex-browser) · [Member signatures and wildcards](https://hooknext.me/en/docs/custom-hook/wildcards)

## Back up, share, and migrate

### Backup and restore

Choose a directory in Settings → Backup and restore, create a manual backup, or enable automatic backups. Backups include configs and the app settings within their scope, not runtime records, target-app data, or APKs. Export records separately.

Review the restore preview and back up your current state first. **A full restore replaces current configs and included settings; it is not a merged config import.**

### Import, share, and migrate from SimpleHook

- Use config sharing or export when sharing selected rules.
- Preview clipboard, file, shared-content, or HTTPS imports and check package names, rules, and conflicts.
- Exact duplicates are unselected by default. For different configs of the same app, explicitly choose whether to keep or replace them.
- For SimpleHook migration, copy its custom configs and select the matching import option in the backup tools. Review, import, check each rule, enable and save it, confirm scope, and restart to test. Review extensions and environment settings separately.

### Export Frida scripts

Choose Export to Frida script in the backup tools, select custom configs, and save the generated files. Review skipped entries in the export summary and verify the result in your own Frida environment. **Frida script export is available today** and is separate from the Frida integration on the roadmap.

[Full guide: backup and migration](https://hooknext.me/en/docs/configuration/backup) · [Frida export](https://hooknext.me/en/docs/configuration/frida-export)

## Web workbench and MCP

### Use your browser

1. Open Settings → LAN Web access, choose access scope, port, and password, then start the service.
2. From a computer, use the displayed LAN address and the same trusted network as your phone.
3. Edit configs in tabs, open extension settings popovers, or inspect records.
4. Choose Open in new floating window in a record's action menu. Fields also offer Open in a floating view. Move and resize windows to compare content.
5. After saving, check writing, fully restart the target app, and refresh Records to verify.

`127.0.0.1` refers only to the Android device itself and is not a connection address for another computer. Set an access password for LAN use and stop the service when finished.

### Connect an MCP client

Enable MCP in its settings, start with read-only access, and copy MCP config from beside the address into a compatible client. Increase authorization only when you need to edit. Connection configs may contain a token; do not publish them.

[Full guide: LAN Web](https://hooknext.me/en/docs/remote-access/web) · [MCP setup](https://hooknext.me/en/docs/remote-access/mcp-client)

## Appearance and interface scale

Choose a theme, bottom bar, and interface scale in Settings → Appearance and interaction. Scale ranges from **80%–110%**, with **100%** as the default. Try 90% and adjust for your device and reading preferences. This affects HookNext only, not Android or other apps.

The floating liquid glass bottom bar requires Android 13 or later. Other systems can use the available styles.

[Full guide: appearance](https://hooknext.me/en/docs/configuration/appearance)

## FAQ

| Issue | What to check first |
| --- | --- |
| A saved config has no effect | Rule and app switches, write result, scope, and a full target-app restart |
| Root or Shizuku works, but Hooks do not | Work mode does not replace the framework; check module activation and target scope |
| No records | Trigger the target action, refresh, and check recording options and file access |
| Missing class or method | Use DEX to check the target version, class, argument types, and overload |
| The app fails after a change | Disable the rule, check value types and error records, and start again with recording |
| Too many records or slow performance | Narrow the target, disable unnecessary sources, and adjust size and retention limits |
| Normal mode cannot access files | Reauthorize the required directory, check system restrictions, or choose another available mode |
| A computer cannot open Web | Check service status, network, LAN address, port, and client isolation |
| Configs disappeared after restoring | A full restore replaces configs; back up and review the preview first |

For help, provide HookNext and Android versions, framework, work mode, target-app version, and redacted error records.

[Full guide: FAQ](https://hooknext.me/en/docs/troubleshooting/faq) · [Troubleshooting steps](https://hooknext.me/en/docs/troubleshooting/steps)

## Full user guide

| Topic | Website |
| --- | --- |
| Installation and a first test | [Get started](https://hooknext.me/en/docs/getting-started) |
| Custom rules, modes, and values | [Custom Hooks](https://hooknext.me/en/docs/custom-hook) |
| Extensions and sub-settings | [Extensions](https://hooknext.me/en/docs/extensions) |
| Records, folding, and statistics | [Records](https://hooknext.me/en/docs/records) |
| Backups and migration | [Backup and import](https://hooknext.me/en/docs/configuration/backup) |
| Browser and AI clients | [Remote access](https://hooknext.me/en/docs/remote-access) |

## In development

- **Rhino scripting:** write more flexible Hook logic in JavaScript.
- **Frida integration:** connect configs and Frida script workflows more closely.

Frida script export is already available. Priorities may change and no release dates are promised. See the [roadmap](https://hooknext.me/en/docs/roadmap).

## About

HookNext builds on [SimpleHook](https://github.com/littleWhiteDuck/SimpleHook)'s idea of expressing Hooks through configs, with improvements to editing, records, and remote use. SimpleHook custom configs can be migrated but still require review and testing.

Use only on apps and devices you own or are authorized to test. Features depend on your installed version and release notes. Back up before upgrading and remove credentials and private data before sharing.
