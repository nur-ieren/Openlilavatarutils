# Openlilavatarutils

[日本語](README.ja.md)

> [!IMPORTANT]
> This repository's features have been migrated to [DropPin](https://github.com/nur-ieren/DropPin).
>
> This repository is retained for migration and reference purposes.

A Unity Editor shortcut for opening lilAvatarUtils with a selected GameObject.

## Concept

Openlilavatarutils was created to simplify access to lilAvatarUtils during avatar editing.

Instead of opening lilAvatarUtils separately and manually assigning a GameObject, this tool adds a shortcut to the GameObject context menu.

Selecting the shortcut opens the lilAvatarUtils editor window and attempts to assign the selected GameObject as its target.

## Overview

- **Unity Version:** 2022.3.22f1
- **Menu:** `GameObject > Open lilAvatarUtils`
- **Dependency:** lilAvatarUtils

## Features

- **Context Menu Shortcut** — Opens lilAvatarUtils from the GameObject context menu.
- **Automatic Target Assignment** — Attempts to assign the selected GameObject to the opened window.
- **No Direct Assembly Reference** — Uses reflection to locate and interact with lilAvatarUtils, avoiding a direct compile-time dependency.
- **Dependency Check** — Displays a warning dialog if a compatible lilAvatarUtils editor window cannot be found.

## Requirements

- Unity 2022.3.22f1
- lilAvatarUtils installed in the Unity project

## How to use

1. Install lilAvatarUtils in your Unity project.
2. Open your avatar project.
3. Select or right-click the GameObject you want to work with in the Hierarchy.
4. Choose `Open lilAvatarUtils` from the GameObject context menu.

The tool opens the lilAvatarUtils window and attempts to assign the selected GameObject automatically.

## Important notes

- The context menu is available for selected scene GameObjects, not persistent project assets.
- Target assignment uses reflection to find a suitable field in the lilAvatarUtils editor window.
- Compatibility depends on the internal structure of lilAvatarUtils. Changes to its window type or target fields may affect automatic assignment.

## Author

- nur_ieren
- vor_ges

## License

This project is distributed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) (SPDX: `PolyForm-Noncommercial-1.0.0`).

- Noncommercial use, modification, and redistribution are permitted for personal use, hobbies, research, educational institutions, nonprofit organizations, and public institutions.
- Commercial use, including use for business purposes by companies, is not permitted.
- When redistributing this software, you must include a copy of the license terms (or the URL above) and the following `Required Notice` line.
- This is a source-available license, not an open-source license as defined by the Open Source Initiative (OSI).

`Required Notice: Copyright (c) 2026 vor_ges and nur_ieren`
