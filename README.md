# dsh-session-purger

Delete conversations, cut a slice of turns starting from one of your own questions, and purge every artifact a conversation left behind in the DSH Web sidebar.
从 DSH Web 侧边栏里删除对话、从你自己的某句提问开始裁掉后面的一段，并清理这条对话留下的全部产物。

## 中文

### 这个插件做什么

DSH 的会话菜单里只有“归档”。归档只是把对话从侧边栏藏起来，磁盘上的记录还在。

这个插件补了两处入口：会话“…”菜单里的两项，以及每条**你自己提问**下方图标行里的一个剪刀按钮。

会话“…”菜单：

- **删除对话** —— 整个对话从侧边栏消失，会话记录也从磁盘移除。
- **删除对话和全部产物** —— 在上一项的基础上，再清掉这条对话在 DSH 数据目录里留下的一切：会话记录、投影缓存（`storages/session_projcache`）、回收站里残留的副本，以及只有这条对话引用的附件对象。工作区里由对话产生的文件不动。删除前会先列一份清单，写清每一项占多少空间，确认后才动手。

你提问的图标行（就在“复制”旁边）：

- **剪刀按钮：删除这一段对话** —— 你每问一句，这句提问下方就有一个；点它打开片段选择器，并自动选中这句提问所在的轮次 —— 也就是从这句问话开始删。只删掉对话里的某几轮，其余内容保留：
  - **删到末尾**：选中一轮，它和之后的所有轮次都删掉（回到那一轮之前的状态）。
  - **删除中间一段**：选中起始和结束两轮，只删这一段，后面的对话接上继续。

  片段删除会把这条对话的记录就地重写：事件序号重新连续，保留下来的轮次重新编号为从 1 连续递增（DSH 0.3 的严格校验不允许轮次断号），`turn` 字段以及压缩摘要覆盖的范围、工具调用改写、开发者消息引用的请求头、标题引用的提问、图片卸载目标、上传水位等引用关系都会跟着重映射。如果选中的片段仍被压缩摘要、图片卸载或重试记录引用、无法安全重写，插件会在写盘前拒绝并说明原因，不会删坏记录。

  从第一轮开始裁会把整条对话清空，这种情况也会被拒绝（按钮禁用并提示改用右键菜单里的“删除对话”）—— 整条对话有它自己的删除动作。

  删完立刻生效：如果这条对话正开在主面板里，插件会就地重建它的事件窗口，侧栏那行的标题与预览也会跟着重取，**不需要刷新页面**，看到的直接就是删完之后剩下的内容。

删除前都会先停掉这条会话正在运行的 agent，免得一边写一边删。确认框是插件自带的小弹窗，不会弹系统那种 `window.confirm`。

就连当前正显示在主面板里的那条对话也能删：删完这条对话会从主面板收起，重新打开就能看到剩下的内容。

### 安装

支持 DSH 桌面版 `0.2.2-rc.1` 至 `0.4.0-alpha.1`：已在 `0.3.0-rc.5` 和 `0.4.0-alpha.1` 上实测核心日志操作（读取、截断、中段删除、删除）；`0.4.0` 正式版暂不在范围内。

打开 **设置 → 插件 → Add plugin**，输入 `dsh-session-purger`，点 **Install**，再点 **Enable now** 就行，不需要装 Git。

如果所在网络访问 npm 或 GitHub 不方便，也可以去 Release 页面下载 `.tgz`，用本地文件安装。

### 使用

在会话右侧点“…”：

- **删除对话** → 确认。
- **删除对话和全部产物** → 看一眼清单 → 确认。

片段删除在你自己的提问上：把鼠标移到任意一条你的提问，图标行里“复制”旁边会出现剪刀按钮（悬停时按应用内样式显示提示），点开选「删到末尾」或「删除中间一段」→ 点选轮次 → 确认。

删掉就没了，没有撤销，也没有回收站。删之前想清楚。

### 兼容性

目前适配的是 JSONL 的 `session.v4` 存储格式，并用到了几个 DSH 内部接口，所以 DSH 大版本升级之后有可能失效。`engines.dsh` 会按已实测的版本收窄，避免把未验证的 DSH 版本当成可用；遇到问题欢迎开 issue。

MIT 许可。

## English

### What it does

DSH's session menu can archive a conversation, but archiving only hides it from the sidebar — the log stays on disk.

This plugin adds two entry points: two items in the session `…` menu, and one button in the icon row under every question **you** ask.

Session `…` menu:

- **Delete conversation** — the row disappears from the sidebar immediately and the session log is removed from disk.
- **Delete conversation and artifacts** — the same, plus everything that conversation owns inside the DSH data directory: its log, its projection cache row (`storages/session_projcache`), leftover copies in the trash folder, and the attachment objects only it references. Files the conversation produced in your workspace are left alone. A summary is shown first, with the size of each item, and nothing is removed until you confirm.

Your question's icon row (right beside **Copy**):

- **Scissors: delete part of this conversation** — every question you ask gets one; it opens the slice picker with that question's turn already selected, so the cut starts at that question. A few turns are removed and the rest kept:
  - **Cut to the end**: pick a turn and it plus every later turn is removed, taking the conversation back to just before it.
  - **Remove a middle slice**: pick the first and the last turn of the block; the later turns move up to follow the earlier ones.

  A slice edit rewrites the log in place: sequence numbers are made contiguous again, the surviving turns are renumbered densely from 1 (DSH 0.3's strict validation rejects a turn-number gap), and every `turn` field is updated along with compaction shadow ranges, tool rewrites, developer-message header cites, title message refs, image-offload targets, retry state, and upload watermarks. If the chosen slice is still cited by a compaction summary, an image-offload record, or a retry that depends on the removed header, the plugin refuses before writing and says why instead of corrupting the log.

  Cutting from the first turn would empty the conversation, so that edit is refused too — the confirm button stays disabled and points at **Delete conversation** in the context menu, which is the action meant for removing a whole conversation.

Every action stops any agent still running for that session first, so nothing keeps writing while the file is being rewritten. The confirmation is a small in-app dialog rather than a `window.confirm`.

The edit shows up the moment it lands: if the conversation is open in the main pane, its event window is rebuilt in place and the sidebar row's title and preview are re-read — **no page refresh**, you are looking at what is left.

### Install

Supports DSH desktop `0.2.2-rc.1` through `0.4.0-alpha.1`; core log operations were verified on `0.3.0-rc.5` and `0.4.0-alpha.1` (read, truncate, middle-slice removal, delete). The `0.4.0` final release is not covered yet.

Open **Settings → Plugins → Add plugin**, enter `dsh-session-purger`, then click **Install** and **Enable now**. No Git needed.

If npm or GitHub is hard to reach from your network, download the `.tgz` from the release page and install from that local file instead.

### Usage

Session `…` menu:

- **Delete conversation** → confirm.
- **Delete conversation and artifacts** → review the summary → confirm.

Slice removal lives on your own questions: hover one of your messages and a scissors button appears next to **Copy** in its icon row (the hint shows on hover in the app's own tooltip style). Click it, choose *Cut to the end* or *Remove a middle slice* → pick the turns → confirm.

Once deleted, it's gone — no undo and no trash bin. Make sure that's what you want.

### Compatibility

Built for the JSONL `session.v4` layout and a few internal DSH seams, so a major DSH update may break it. `engines.dsh` is kept to tested lines instead of claiming unverified future versions; if you hit a problem, please open an issue.

MIT.