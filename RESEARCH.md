# Free alternatives to Stardock Fences 7 for Windows

Reviewed December 27, 2026 using product documentation, release notes, licenses and selected source files. No apps were installed or tested. Release dates indicate recent maintenance.

**Try [Rust Desktop Icons](https://github.com/Flybrow/rust-desktop-icons/releases/tag/v1.6.1) first for the closest documented Fences 7 experience.** It covers the core desktop workflow and specifically documents masking of filenames, icons and group titles. Choose [PecoFence](https://github.com/DayuanJiang/PecoFence#readme) first if saved searches or Microsoft Store installation matter more. Both can group desktop files in place.

## What Fences 7 adds

[Stardock launched Fences 7 on November 18, 2026](https://www.stardock.com/blog/542914/stardock-releases-fences-7) with pricing starting at $10. Its [Windows 10 and 11 product page](https://www.stardock.com/products/fences/) lists a free trial, subscriptions and a permanent license. The core workflow includes labeled groups, sorting rules, tabbed panels, live folder views, double-click to hide the desktop and **Win + Space** to bring groups above open apps.

The [7.0 and 7.01 changelog](https://www.stardock.com/products/fences/history.cshtml) distinguishes the new version from earlier ones. It adds selective masking with configurable reveal behavior, Windows 11 Mica and automatic themes, live Folder Portal searches using Windows Search indexing, lasso selection to move several groups together and desktop-only single-click opening. The December 10 update fixes positioning and recovery around taskbar changes. Masking helps during screen sharing. Anyone who can open a file still has access to it.

## Open-source shortlist

| Project and December 2026 version | What it covers | What to check before using it |
| --- | --- | --- |
| [Rust Desktop Icons](https://github.com/Flybrow/rust-desktop-icons) · [MIT](https://github.com/Flybrow/rust-desktop-icons/blob/main/LICENSE) · [1.6.1, Dec 25](https://github.com/Flybrow/rust-desktop-icons/releases/tag/v1.6.1) | [Features](https://github.com/Flybrow/rust-desktop-icons/blob/main/docs/features.md) include roll-up, tabs, portals, rules, Peek, filtering, privacy masking, group movement, single-click opening and layouts per display setup. | Windows 10/11 64-bit. The MSI is unsigned. Leave [Keep files on the desktop](https://github.com/Flybrow/rust-desktop-icons/blob/v1.6.1/docs/guide.md#where-your-files-are) enabled. Turning it off moves files into local app storage, potentially outside OneDrive. |
| [PecoFence](https://github.com/DayuanJiang/PecoFence) · [Apache 2.0](https://github.com/DayuanJiang/PecoFence/blob/main/LICENSE) · [0.5.7, Dec 25](https://github.com/DayuanJiang/PecoFence/releases/tag/v0.5.7) | Live folder browsing, saved searches, tabs, Peek, roll-up, quick hide, rules, layout snapshots and a CLI. | Windows 10/11, WebView2 for Settings. The [Microsoft Store version](https://apps.microsoft.com/detail/9MV6WG3XNWSX) is signed. The GitHub installer and ZIP are unsigned. Automatic sorting leaves files in place. Dragging into a real folder can move them. |
| [GlassDeck](https://github.com/redon-gfx/GlassDeck) · [MIT](https://github.com/redon-gfx/GlassDeck/blob/main/LICENSE) · [0.2.0, Dec 24](https://github.com/redon-gfx/GlassDeck/blob/main/CHANGELOG.md) | Portable .NET 8/WPF panels, tabs, Peek, saved searches and live folders. Dragged items become references. Rules change what appears in a panel. | Young project with unsigned binaries. A useful starting point for a C# app where organizing a file should leave its path alone. |
| [DeskBox](https://github.com/Tianyu199509/DeskBox) · [GPL-3.0-only or commercial](https://github.com/Tianyu199509/DeskBox/blob/main/LICENSING.md) · [1.6.5, Dec 23](https://github.com/Tianyu199509/DeskBox/releases/tag/v1.6.5) | WinUI 3 widgets, tabbed groups, real folders, search and native ARM64 support. | Map an existing folder to view it in place. The separate organization tool can move files and offers a preview and undo. |
| [Desktop Frames +](https://github.com/limbo666/DesktopFramesPlus) · [MIT](https://github.com/limbo666/DesktopFramesPlus/blob/main/License.md) · [2.9.10.573, Dec 13](https://github.com/limbo666/DesktopFramesPlus/releases/tag/2.9.10.573) | Portable Windows 10/11 app with shortcut panels, live folders, tabs, app-triggered workspace profiles, search and layout recovery. Useful if you prefer .NET 8. | Requires the .NET 8 Desktop Runtime. Its automatic rules can move real files. Start with shortcut panels and leave automation off until tested. |
| [DeskFence](https://github.com/ZeppelinTsai/deskfence) · [MIT](https://github.com/ZeppelinTsai/deskfence/blob/main/LICENSE) · [1.0.0, Dec 15](https://github.com/ZeppelinTsai/deskfence/releases) | Smaller Python option with offline operation, collapsible groups, one-click sorting, undo, quick hide and folder portals. | Ordinary groups move files into `%USERPROFILE%\DeskFences` by default. This can remove them from OneDrive sync. Use folder portals for an in-place view. |

[NeoFences](https://github.com/CipherSnowden/neo-fences) is another free option for Windows 11 that groups links and displays live folders. Its author reserves modification rights, so exclude it as a base for an open-source fork.

## How the two closest options compare

Both support collapsible groups, tabs, rules and double-click hiding. Both use **Ctrl + Alt + Space** for Peek. The differences below come from the [Rust Desktop Icons 1.6.1 guide](https://github.com/Flybrow/rust-desktop-icons/blob/v1.6.1/docs/guide.md) and the [PecoFence 0.5.7 manual](https://github.com/DayuanJiang/PecoFence/blob/v0.5.7/README.md).

| Task | Rust Desktop Icons | PecoFence |
| --- | --- | --- |
| Find a file without opening Explorer | Filter a portal by filename pattern or type to narrow a panel. | Filter a panel or save a live search such as downloads from the past week. |
| Share a screen | Selectively mask names, icons and group titles. | Double-click to hide panels. Selective masking was unconfirmed in the [feature list](https://github.com/DayuanJiang/PecoFence/blob/v0.5.7/docs/FEATURES.md). |
| Change displays | Recall a layout for each monitor setup and save up to ten named layouts. | Swap panels between displays and recover layouts from snapshots or daily backups. |
| Extend the app | [Rust and Win32](https://github.com/Flybrow/rust-desktop-icons/blob/v1.6.1/CONTRIBUTING.md#architecture) with separate logic for layout, rules and masking. | [Rust with Direct2D and WebView2 settings](https://github.com/DayuanJiang/PecoFence/blob/v0.5.7/docs/DEVELOPMENT.md#architecture). Try its bundled CLI before forking for custom automation. |

## Defaults that affect the decision

- **Rust Desktop Icons** [loads a DLL into Windows Explorer](https://github.com/Flybrow/rust-desktop-icons/blob/main/CONTRIBUTING.md#architecture) to keep pinned icons out of the normal desktop view. Test in a disposable Windows environment if you want to evaluate that integration before installing on a daily-use PC.
- **Screen sharing** requires configuration in Rust Desktop Icons. In [1.6.1's privacy settings](https://github.com/Flybrow/rust-desktop-icons/blob/v1.6.1/src/domain/privacy.rs), masking starts off and group titles have a separate switch that also starts off. Peek reveals items in Hover and Desktop modes. Choose **Never** for automatic reveal if you need them to stay masked.
- **PecoFence** enables [usage statistics](https://github.com/DayuanJiang/PecoFence/blob/main/docs/USAGE_STATS.md) by default. Disable **Help improve PecoFence** during setup or under **Settings → About** to opt out.

## Use, fork or build

1. **Test first.** Use a temporary Windows profile with sample files and shortcuts. Compare automatic sorting with dragging into a live folder. Verify paths in Explorer, try a portal filter, switch monitors, restart Explorer and exit the organizer. Confirm the original desktop remains usable. Test masking with a sample screen recording before relying on it.
2. **Fork only for a specific gap.** Favor Rust Desktop Icons for selective privacy or PecoFence for saved searches and automation. Neither project's documentation establishes exact parity with Stardock's Mica rendering, lasso behavior and indexed portal queries. For an MIT fork, preserve the copyright and permission notices. For PecoFence, follow [Apache 2.0 section 4](https://www.apache.org/licenses/LICENSE-2.0#redistribution) and retain applicable [project and third-party notices](https://github.com/DayuanJiang/PecoFence/blob/main/NOTICE).
3. **Build independently if testing reveals a fundamental mismatch.** Start with resizable groups that store references to files, live folder views and recoverable layouts. Prove that restarting Explorer, disconnecting a monitor and uninstalling leave files intact before adding rules, Peek and privacy controls.
