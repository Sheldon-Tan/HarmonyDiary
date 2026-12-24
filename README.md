# HarmonyDiary · A two-page OpenHarmony diary in ArkUI

<p align="center">
  <a href="https://github.com/Sheldon-Tan/HarmonyDiary/blob/main/build-profile.json5"><img alt="OpenHarmony · API 12" src="https://img.shields.io/badge/OpenHarmony-API%2012-0078D4"></a>
  <a href="https://github.com/Sheldon-Tan/HarmonyDiary/tree/main/entry/src/main/ets/pages"><img alt="language · ArkTS" src="https://img.shields.io/badge/language-ArkTS-007F86"></a>
  <a href="https://github.com/Sheldon-Tan/HarmonyDiary/blob/main/entry/src/main/ets/pages/Index.ets"><img alt="UI · ArkUI" src="https://img.shields.io/badge/UI-ArkUI-8656BE"></a>
  <a href="https://github.com/Sheldon-Tan/HarmonyDiary/blob/main/entry/src/main/ets/pages/DiaryEdit.ets"><img alt="state · AppStorage" src="https://img.shields.io/badge/state-AppStorage-B25521"></a>
  <a href="https://github.com/Sheldon-Tan/HarmonyDiary/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/github/license/Sheldon-Tan/HarmonyDiary"></a>
</p>

**English** · [简体中文](README.zh-CN.md)

Write a short entry, add a mood and find it again by searching for a tag. This small OpenHarmony **API 12** project shows how two ArkTS pages share state with `AppStorage` and `@StorageLink`.

**[Read the list page](entry/src/main/ets/pages/Index.ets)** · [Open the editor](entry/src/main/ets/pages/DiaryEdit.ets) · [Run the example](#run-the-example)

> Entries live in memory. Closing the app process can clear them. Use sample text when exploring the app.

## Run the example

Before updating an older clone, back up your local SDK and signing settings outside the repository. Reconfigure them in DevEco Studio after pulling.

1. [Download the source](https://github.com/Sheldon-Tan/HarmonyDiary/archive/refs/heads/main.zip) and open the folder containing [build-profile.json5](build-profile.json5) in DevEco Studio with the OpenHarmony API 12 SDK.
2. Sync dependencies in DevEco Studio or run `ohpm install` in the project root. Select the `entry` module and choose a compatible emulator or device. Configure your SDK and device signing locally. Check `build-profile.json5` before committing so paths and signing details stay private.
3. Run the module. In the Chinese interface, tap **+**, enter a title and body and choose one of five moods. Tap **+ 添加标签** (Add tag), type `garden`, tap **添加** (Add), then **保存** (Save).
4. Tap **搜索** (Search) and enter `garden`. Open the result, edit it and save again. **删除日记** deletes the entry immediately.

## Code tour

| File | What to look for |
| --- | --- |
| [main_pages.json](entry/src/main/resources/base/profile/main_pages.json) | The two registered routes |
| [Index.ets](entry/src/main/ets/pages/Index.ets) | `getFilteredDiaries()` searches titles, text and tags without regard to case. Selecting an entry passes its ID to the editor. |
| [DiaryEdit.ets](entry/src/main/ets/pages/DiaryEdit.ets) | The editor copies the selected entry and its tags. `saveDiary()` checks for a title and body, then replaces the shared array. |

**Try a small change** — The list shows the first two tags using `diary.tags.slice(0, 2)`. Add three tags to an entry, search for the hidden third one, then adjust that limit and compare the list.

## License

The original project code is licensed under the [MIT License](LICENSE). OpenHarmony, its SDK, third-party packages, template resources and icons retain their own terms.
