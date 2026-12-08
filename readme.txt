=== Unstoppable Media Folders ===
Contributors: paramedic192
Tags: media library, folders, media organization, attachments, taxonomy
Requires at least: 5.8
Tested up to: 7.1
Stable tag: 1.2.0
Requires PHP: 7.4
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Organize the WordPress Media Library into virtual, nestable folders without moving any files. Existing image URLs never change.

== Description ==

Unstoppable Media Folders adds a folder sidebar to your WordPress Media Library so you can keep images, PDFs, and other attachments tidy.

Folders are **virtual**: assigning a file to a folder only records a relationship in the database using a native WordPress taxonomy. Nothing is moved on the server, so every existing media URL keeps working.

**Features**

* Hierarchical "Media Folders" taxonomy attached to attachments.
* Folder sidebar on the Media Library (list and grid modes).
* Create, rename, delete, and nest folders (requires the `upload_files` capability).
* All Media, Uncategorized, and your own folders shown as a tree.
* Filter the library by clicking a folder.
* Assign one or more folders per item from the attachment details panel.
* Bulk "Move to: folder" actions in list view.
* Drag-and-drop media onto folders.
* Native "Folders" dropdown filter inside the media modal (block editor compatible).
* Deleting a folder never deletes media — items fall back to Uncategorized.

== Installation ==

1. Upload the `unstoppable-media-folders` folder to `/wp-content/plugins/`.
2. Activate the plugin through the **Plugins** menu in WordPress.
3. Open **Media** and use the **Folders** sidebar.

== Frequently Asked Questions ==

= Does this move my files? =
No. Folders are stored as taxonomy terms in the database. Files stay exactly where they are and URLs do not change.

= Will it interfere with WooCommerce product images? =
No. It only adds an optional folder relationship and never alters the attachment, its URL, or its usage.

= Who can manage folders? =
Any user with the `upload_files` capability (Authors and above by default).

== Screenshots ==

1. The folder sidebar in the Media Library — All Media, Uncategorized, and your own folders with item counts, plus per-folder add, rename, and delete controls.
2. Media organized into folders. Assign or move items between folders without moving a single file or changing any URL.
3. Start organizing in seconds — create your first folder right from the sidebar.

== External Services ==

This plugin does not connect to, or send any data to, external services. It makes no remote requests, includes no tracking or telemetry, and has no license or activation system. All functionality runs entirely on your own site using the native WordPress taxonomy system.

== Changelog ==

= 1.2.0 =
* Performance (admin): the Media Library folder sidebar no longer recalculates counts on every open. Folder counts are maintained as media changes and the tree is cached, so opening the library is much lighter on large sites.
* Performance (admin): replaced the unbounded "uncategorized" lookup with a bounded count query so it no longer loads every attachment ID into memory.
* Counts stay accurate after uploads, folder assignments, moves, deletions, and folder create/rename/delete. No change to features or permissions; no front-end impact.

= 1.1.4 =
* Fixed: the folder row buttons (add subfolder, rename, delete) rendered on top of the folder icon and could overlap each other. They now sit on the right of each folder row, are always visible (and work on touch screens), and are evenly spaced.

= 1.1.1 =
* New: when a folder is selected in the Media Library, files you upload are automatically filed into that folder. Selecting All Media or Uncategorized uploads with no folder, as before.
* New: drag-and-drop now moves your whole selection. Select multiple items (checkboxes in list view, or Bulk select in grid view) and drag any one of them onto a folder to move them all.
* Multi-select drag now detects your selection across grids customized by other plugins.

= 1.0.7 =
* Fixed: on sites with other plugins that customize the Media Library, the folder filter could stop the grid uploader from working (files silently returned to the drop screen). The filter is now fully isolated so it can never block uploads or the media frame.

= 1.0.6 =
* Fixed: folder names could still render under the folder icon with certain themes; the sidebar layout is now forced so the icon and name never overlap.

= 1.0.5 =
* Fixed: folder names could appear cut off behind the folder icon under some themes; hardened the sidebar layout so the icon and name never overlap.

= 1.0.4 =
* Fixed: the confirm button on the inline folder form now shows a crisp check icon (switched from the icon font to inline SVG for reliable rendering).

= 1.0.3 =
* Fixed: dragging an item onto a folder now moves it into that single folder instead of leaving a copy in its previous folder.
* Fixed: alignment of the confirm/cancel buttons on the inline folder form.
* Accessibility: the folder tree is now a full ARIA tree with keyboard navigation (arrow keys, Home/End, Enter/Space to open, F2 to rename, Delete to remove).
* Performance: replaced a deprecated browser event and a polling timer with a MutationObserver.
* Added a friendly empty state and a translation template (.pot).

= 1.0.1 =
* Code quality: resolved Plugin Check warnings. Documented that all AJAX handlers verify their nonce via a shared helper, and prefixed file-scope variables in uninstall.php.

= 1.0.0 =
* Initial release.

== Upgrade Notice ==

= 1.2.0 =
Admin-only performance improvements for the Media Library folder sidebar on large sites. No feature or permission changes.

= 1.1.4 =
Fixes the folder action buttons (add/rename/delete) that were misplaced and overlapping.

= 1.1.1 =
Uploads now go straight into the selected folder. Also includes the 1.0.7 uploader-conflict fix.

= 1.0.7 =
Fixes a conflict that could block Media Library uploads on sites with other media plugins. Recommended.

= 1.0.6 =
Stronger fix for folder names overlapping their icons.

= 1.0.5 =
Fixes folder names overlapping their icons in the sidebar.

= 1.0.4 =
Minor UI fix for the add-folder button icon.

= 1.0.3 =
Keyboard accessibility, performance and translation improvements, plus drag-move and UI fixes.

= 1.0.1 =
Code-quality pass for Plugin Check compliance. Recommended.

= 1.0.0 =
Initial release.
