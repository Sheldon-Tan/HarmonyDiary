# HarmonyDiary · 用 OpenHarmony 日记本学 ArkUI 状态共享

<p align="center">
  <a href="https://github.com/Sheldon-Tan/HarmonyDiary/blob/main/build-profile.json5"><img alt="OpenHarmony · API 12" src="https://img.shields.io/badge/OpenHarmony-API%2012-0078D4"></a>
  <a href="https://github.com/Sheldon-Tan/HarmonyDiary/tree/main/entry/src/main/ets/pages"><img alt="language · ArkTS" src="https://img.shields.io/badge/language-ArkTS-007F86"></a>
  <a href="https://github.com/Sheldon-Tan/HarmonyDiary/blob/main/entry/src/main/ets/pages/Index.ets"><img alt="UI · ArkUI" src="https://img.shields.io/badge/UI-ArkUI-8656BE"></a>
  <a href="https://github.com/Sheldon-Tan/HarmonyDiary/blob/main/entry/src/main/ets/pages/DiaryEdit.ets"><img alt="state · AppStorage" src="https://img.shields.io/badge/state-AppStorage-B25521"></a>
  <a href="https://github.com/Sheldon-Tan/HarmonyDiary/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/github/license/Sheldon-Tan/HarmonyDiary"></a>
</p>

[English](README.md) · **简体中文**

写一段日记，选个心情，加上标签，再用标签把它找出来。项目基于 OpenHarmony **API 12** 和 ArkTS，演示列表页和编辑页如何通过 `AppStorage` 与 `@StorageLink` 共享数据。

**[阅读列表页](entry/src/main/ets/pages/Index.ets)** · [查看编辑页](entry/src/main/ets/pages/DiaryEdit.ets) · [运行示例](#运行示例)

> 日记只保存在内存中，应用进程结束后可能丢失。体验时建议使用示例文字。

## 运行示例

更新旧版仓库前，请将本机 SDK 和签名设置备份到仓库外。拉取更新后，在 DevEco Studio 中重新配置。

1. [下载并解压源码](https://github.com/Sheldon-Tan/HarmonyDiary/archive/refs/heads/main.zip)，使用安装了 OpenHarmony API 12 SDK 的 DevEco Studio 打开包含 [build-profile.json5](build-profile.json5) 的目录。
2. 在 DevEco Studio 中同步依赖，或在根目录运行 `ohpm install`。选择 `entry` 模块和兼容的模拟器或设备。根据本机环境配置 SDK 路径，真机调试时按提示配置自己的签名。提交前检查 `build-profile.json5`，避免提交本机路径或签名信息。
3. 运行后点 **+**，填好标题和内容。心情可选开心、难过、平静、兴奋或生气。点「+ 添加标签」，输入「散步」，点「添加」再保存。
4. 回到列表页，点「搜索」输入「散步」。点击结果可以继续编辑。「删除日记」会立即删除该条记录。

## 源码导读

| 文件 | 建议关注的地方 |
| --- | --- |
| [main_pages.json](entry/src/main/resources/base/profile/main_pages.json) | 列表页和编辑页的路由注册 |
| [Index.ets](entry/src/main/ets/pages/Index.ets) | `getFilteredDiaries()` 忽略大小写，在标题、正文和标签中搜索。点击日记后将 ID 传给编辑页。 |
| [DiaryEdit.ets](entry/src/main/ets/pages/DiaryEdit.ets) | 编辑前复制原日记和标签，`saveDiary()` 检查标题和正文，再更新共享数组。 |

**动手试试**　列表页通过 `diary.tags.slice(0, 2)` 显示前两个标签。给日记加三个标签，看看能否搜到没显示的第三个，再改一下数量限制观察列表的变化。

## 许可证

本项目的原创代码采用 [MIT 许可证](LICENSE)。OpenHarmony、SDK、第三方依赖、模板资源和图标沿用各自的许可条款。
