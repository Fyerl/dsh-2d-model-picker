# Changelog

All notable changes to this project will be documented in this file.

## [1.1.2] - 2026-12-19
- Restore the model grid on DSH 0.3 while keeping support for the DSH 0.2 catalog API.
- Distinguish a failed catalog request from an empty model list and retry when the picker reopens.

## [1.1.1] - 2026-11-28
- Show provider labels only when selectable models come from multiple providers.
- Align the team mode label with the model names and the switch with the final effort column. Use the picker's violet accent when team mode is enabled.
- Keep the drag handle and its glow visible at the grid edges, including over the team mode divider.

## [1.1.0] - 2026-11-24
- Show the provider for each model in the grid and for the current selection in the composer.
- Refresh the model picker after model and provider settings change, without reloading the page.
- Control DSH's session Team mode from the 2D picker on hosts that support it.

## [1.0.1] - 2026-11-04
- Fix DSH plugin metadata loading by reducing the bundled PNG icon below the host's 256 KiB limit.
- Add an icon-size check to prevent oversized assets from shipping again.

## [1.0.0] - 2026-11-04
- Fix English README selection in npm by naming the Chinese translation `README-zh-CN.md`.
- Embed the updated original-resolution, 60 fps MP4 in both READMEs and remove redundant video links.
- Document in-app installation, the required CLI profile, and enabling custom plugin indexes.
- Use absolute README links for npm and GitHub, and make contributor-facing documents English-first.

## [0.1.1] - 2026-11-04
- Rename the plugin to **2D Model Picker / 二维模型选择器**, with the repository, npm package, and plugin ID unified as `dsh-2d-model-picker` (previously `dsh-model-matrix`).
- Replace the logo and add an animated demo with the original MP4.
- Make English the default README, with a Chinese version and a concise demo → quick start → introduction structure.
- Serve the plugin index directly from the renamed GitHub repository.

## [0.1.0] - 2026-11-04
- Initial release: 2D model × reasoning-effort matrix selector replacing the native model picker.
