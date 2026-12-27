# 更新日志 · Changelog

[首页与下载 · Downloads](README.md#downloads)

## 2026-12-27 · macOS [0.4.47](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.47)

小窗口也能一排看完最多 10 张暂存截图。工具栏按用途分组，按钮顺序和快捷键保持不变，网页可用高度不变。

「连截」每次暂存一张。准备好后，点高亮的「一起发送」或「添加到聊天」。等待附件时，底栏的「停止发送」旁多了一个停止图标，方便找到。

See up to 10 queued screenshots in one row, even in the smallest window. The toolbar groups related controls without changing their order, shortcuts or the space available for the webpage.

Each click on **连截** queues one screenshot. When ready, choose the highlighted **一起发送** (send together) or **添加到聊天** (add to chat) button. A stop icon makes **停止发送** easier to find in the status bar while attachments load.

## 2026-12-27 · macOS [0.4.46](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.46)

连续上传截图时切换 AI 平台，Parallel Desk 会停止添加这组剩余的图片。切回原平台后，新一组截图可以正常提交。已交给网页的附件可能还在原对话的草稿中，请先核对再补图。

切换平台后，尚未提交的截图仍可移除或清空，回到原对话即可继续。读屏工具现在能读出「连截」「停止发送」和每张暂存截图的序号。

Switching AI providers during a batch upload stops Parallel Desk from adding the remaining images. When you switch back, you can submit a new batch without waiting for the old one. Check the original draft before adding more images, as it may still contain attachments the page already received.

You can remove or clear queued screenshots after switching providers. Return to the original chat to continue. Screen readers can now identify the batch capture and stop buttons and announce each queued image’s position.

## 2026-12-12 · macOS [0.4.45](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.45)

截图时，窗口底部会分别显示已交给网页的张数、已加载的预览数和等待时间。普通截图在自动发送前可点「停止发送」，方便先核对附件。点右下角的百分比，可在紧凑小窗和阅读窗口之间切换，或还原上次位置和大小。今后检查更新时，只有新版附带对应的 Mac 安装包才会提示必须更新。

The status line now shows how many screenshots the page has received, how many previews have loaded and how long you’ve waited. Choose **停止发送** to review attachments before automatic sending. Click the percentage at the bottom right to switch between compact and reading layouts or restore the previous window size and position. The app now requires an update only when a newer release includes the matching Mac installer.

## 2026-12-08 · macOS [0.4.44](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.44)

在 ChatGPT 中连续添加截图时，网页一接手上一张，Parallel Desk 就可以继续添加下一张，无需等待缩略图出现。窗口底部会显示「已交给网页 3/3 张」这样的进度。全部附件就绪后才会自动发送。如果网页报告上传失败，应用会停止自动发送，方便你补齐附件后手动发送。

When adding several screenshots to ChatGPT, Parallel Desk can now pass along the next image as soon as the page handles the previous paste, even while its preview is still loading. The status line shows how many screenshots have been handed to the page. Automatic sending waits until every attachment is ready. If an upload fails, you can replace the failed attachment and send the message manually.

## 2026-12-08 · macOS [0.4.42](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.42)

连续截图后，如果 ChatGPT 的附件框支持批量添加，Parallel Desk 会按顺序一次交入整组截图。网页仍可能逐张显示预览。开启自动发送后，应用会等所有附件就绪再发送。截图清晰度与上一版相同。

Parallel Desk can now hand several screenshots to ChatGPT in capture order in one step when its attachment field supports it. Previews may still appear one at a time. Automatic sending waits until every attachment is ready. Image quality stays the same.

## 2026-12-06 · macOS [0.4.41](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.41)

在豆包长对话中使用「复制最新回答」时，应用只读取最后一条 AI 回复。

Copying the latest reply in a long Doubao chat now reads only the last AI response.

## 2026-11-25 · macOS [0.4.40](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.40)

连截时，每截一张就准备一份上传副本，结束后按原顺序一起上传。副本可通过无损压缩缩小体积，桌面保留全分辨率原图。

Each screenshot is prepared for upload as you capture it. The batch uploads in order when you finish. Upload copies use lossless compression when it saves space. Full-resolution originals are saved to the Desktop.

## 2026-11-21 · macOS [0.4.38](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.38)

截图上传或 AI 回复期间，也可将鼠标移到屏幕右上角来隐藏或打开聊天窗口。切换窗口时，单张和整组截图都能继续上传。

The top-right hot corner now works while screenshots upload or the AI writes a reply. Single screenshots and batches keep uploading when you hide or reopen the chat.

## 2026-11-06 · macOS [0.4.37](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.37)

修复了 ChatGPT 长对话加载历史消息时，答案提示偶尔误报「对话内容已变化」并停止显示的问题。

Fixed a false “conversation changed” warning that could stop answer hints when ChatGPT loaded earlier messages in a long chat.

## 2026-11-04 · macOS [0.4.36](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.36)

新增双侧键模式。用一个鼠标侧键逐张截图，再按另一个键整组上传，每组最多 10 张。修复了隐藏窗口时整组截图偶尔未发出，以及 ChatGPT 单字母答案提示偶尔未显示的问题。

Added a two-button capture mode. Use one mouse side button to capture up to 10 screenshots and the other to upload them together. Fixed intermittent failures to send batches from a hidden window or display single-letter answer hints from ChatGPT.

## 2026-11-03 · macOS [0.4.35](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.35)

新增鼠标侧键截图。单击侧键截取全屏。按住侧键滚动，在想截取的位置稍停，松开后整组上传，每组最多 10 张。

Added mouse side-button capture. Click once for a full-screen screenshot. For a batch, hold the button while scrolling, pause at each section you want to capture, then release to upload up to 10 images together.

## 2026-10-27 · macOS [0.4.34](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.34)

新增豆包，支持截图上传后自动发送、鼠标旁的答案提示和简短答案自动复制。连续截图可以合并为一条消息。

Added Doubao with automatic sending after screenshot uploads, answer hints beside the pointer, and automatic copying of short answers. Multiple screenshots can be sent in one message.

## 2026-10-26 · macOS [0.4.33](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.33)

修复了隐藏窗口中 ChatGPT 输入框自动换行时，截图上传可能中断的问题。窗口底部会保留上次失败的原因，直到下次截图。首次授权检查后，应用会在后台检查授权是否已撤销。

Fixed uploads stopping when ChatGPT reformatted the draft in a hidden window. The status line keeps the last error until the next capture. After the initial license check, the app checks for revoked licenses in the background.

## 2026-10-22 · macOS [0.4.32](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.32)

新增 ChatGPT 简短答案自动复制。开启后，本次截图对应的答案生成完毕时会自动复制一次，替换剪贴板原有内容。重启应用后，此开关自动关闭。

Added automatic copying of short answers from ChatGPT. When enabled, it replaces the clipboard contents once the answer to your screenshot is complete. The setting turns off when you restart the app.

## 2026-10-19 · macOS [0.4.31](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.31)

`Option + P` 开关答案提示，`Option + A` 再次显示上一次答案 5 秒。鼠标移到屏幕边缘时，标签可随指针移出屏幕。

`Option + P` toggles answer hints. `Option + A` shows the last answer again for five seconds. The label follows the pointer even when part of it falls outside the screen.

**2026-10-20 · 安装器修订 / Installer update**

安装器加入使用说明，可在安装前查看快捷键、连截和权限说明。已安装 0.4.31 的用户无需重装。

The installer now includes a guide to shortcuts, batch capture, and permissions. Existing 0.4.31 users do not need to reinstall for this change.

## 2026-10-17 · macOS & Windows [0.4.30](https://github.com/Shawnxx20100217/yunxi-ai/releases/tag/v0.4.30)

macOS 和 Windows 均支持按设备离线激活、限时授权和授权撤销。Windows 用户可下载 x64 安装器或 ZIP 压缩包。

Both the macOS and Windows editions support device-bound offline activation, time-limited licenses, and license revocation. The Windows version is available as an x64 installer or ZIP.

## 2026-10-11 · macOS 0.4.24

修复 Retina 屏幕的全屏截图存档。新截图以全分辨率 PNG 保存到桌面，上传使用轻量副本。

Fixed the resolution of full-screen captures on Retina displays. New screenshots are saved to the Desktop as full-resolution PNGs, with a smaller copy used for uploads.
