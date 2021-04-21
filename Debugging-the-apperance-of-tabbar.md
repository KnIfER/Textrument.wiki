|[Tab Control Styles](https://docs.microsoft.com/en-us/windows/win32/controls/tab-control-styles)||
|  ----  | ----  |
| TCS_BUTTONS  | Tabs appear as buttons, and no border is drawn around the display area. |
|[Improve multi-line mode for tab interface](https://gayhub.com/notepad-plus-plus/notepad-plus-plus/commit/e1125f0bbc6632f037c7511368c01e55bfaa447e#commitcomment-21052348)||
| 6 Mar 2017 |  the old one is real tab interface in multi-line mode. It doesn't allow selected tab to maintain its position. The new one is tab with button style - it's uglier but the position remains the same on selection.
||
||
|[tabs flickering](https://github.com/notepad-plus-plus/notepad-plus-plus/commit/3ef269d952a613c60eb44639fff7ea6407f6f209)|`if (mask & BufferChangeRecentTag) ::SendMessage(_hParent, WM_SIZE, 0, 0);`|
| [7 Jul 2012 bitbucket](https://bitbucket.software-quality-lab.com/projects/EIS/repos/notepad-plus-plus/browse/PowerEditor/src/ScitillaComponent?at=7ff45581650af8b36c46e2d66f63d8bcd6e26eb6) |  [BUG_FIXED] (Author: Andreas Jonsson) Fix a GUI bug: it shows empty tab row while closing a last tab in a row (in the multi-line tab mode). |


https://gayhub.com/notepad-plus-plus/notepad-plus-plus/commit/7085e6972494253aa1d7c0a787ae8414c8f9387e

https://gayhub.com/notepad-plus-plus/notepad-plus-plus/commit/3c7977ecba695788052732e0b9c8a52e82b1ea41
