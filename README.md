# Flathub 提交说明

`io.gitlab.qq3957043516.KeyboardSee.yml` 是面向 Flathub 的 manifest 模板，源固定为
`https://gitlab.com/qq3957043516/keyboardsee.git` 的 `v1.0.1` 标签。

## 当前方案

- 输入读取使用 `--device=input`，只暴露 `/dev/input`，不再使用范围过大的
  `--device=all`。
- niri/KWin 会把 `zwlr_layer_shell_v1` 从沙盒 Wayland 客户端中隐藏，因此
  Flatpak 版通过 `--talk-name=org.freedesktop.Flatpak` 调用
  `flatpak-spawn --host`，在宿主机运行仓库内静态编译的
  `keyboardsee-relay`。应用不会在宿主机执行任意用户命令。
- 中继源码是 `tools/wayland-relay.c`，构建时由 `KEYBOARDSEE_BUILD_RELAY=ON`
  生成，没有下载预编译二进制。

## 提交前需要做

1. 当前 `looks/keyboard.png` 是整屏截图，能表达核心功能，但 Flathub 质量指南更希望
   只截应用窗口（带阴影、不要桌面壁纸），宽度约 1000px。提审前最好再补一张干净的
   窗口截图。
2. 用 Flathub 的 Builder 在本地构建并运行：

   ```bash
   flatpak install -y flathub org.flatpak.Builder
   flatpak run --command=flatpak-builder-lint org.flatpak.Builder manifest \
     flathub/io.gitlab.qq3957043516.KeyboardSee.yml
   flatpak-builder --user --install --force-clean build-flathub \
     flathub/io.gitlab.qq3957043516.KeyboardSee.yml
   ```

3. 在 PR 中逐项解释权限，尤其是：
   - `--device=input`：全局按键监听是核心功能；
   - `--talk-name=org.freedesktop.Flatpak`：只用于启动仓库内置的 Wayland 中继，
     因为合成器对沙盒隐藏 layer-shell；
   - 读取 `kxkbrc`、`kdeglobals`、字体和用户声音包的只读权限；
   - `~/.config/niri:ro` 用于适配 niri 等平铺式 Wayland 合成器。
   - 本地音频文件通过系统文件选择器/portal 读取，因此不再申请 `xdg-music`、
     `xdg-download` 权限。
4. 确认 `v1.0.1` 标签已推送，且 AppStream 截图 URL 指向该标签。
   当前 GitLab 仓库的 Issues 功能未开启，metainfo 的 bugtracker 暂时指向仓库首页；
   建议在 GitLab 打开 Issues 后改回 `/-/issues`。
5. 向 `flathub/flathub` 的 `new-pr` 分支提交 PR。

## App ID 与验证

应用 ID 已改为 `io.gitlab.qq3957043516.KeyboardSee`，使用 GitLab 仓库所有者账号
在 Flathub Developer Portal 完成验证即可。

旧 ID `org.keyboardsee.KeyboardSee` 已写入 desktop 文件的
`X-Flatpak-RenamedFrom`，并在 metainfo 中加入 `provides` / `replaces`。
应用启动时会把旧 Flatpak 配置复制到新 ID 的配置目录，不会删除旧配置。

## 本地 linter 结果

`flatpak-builder-lint manifest` 只剩一个错误：

- `appid-url-not-reachable`：linter 会把 `KeyboardSee` 拼成
  `https://gitlab.com/qq3957043516/KeyboardSee`，GitLab 返回 301 到小写仓库名。
  可以在提交 PR 时申请例外，或把 App ID 最后一段改成全小写
  `io.gitlab.qq3957043516.keyboardsee` 来直接通过。后者需要再做一次完整的 ID 改名。

其余是已知 warning：`finish-args-flatpak-spawn-access` 和
`module-keyboardsee-source-git-no-commit-with-tag`（源已固定到 tag，可接受）。

## 风险

`--talk-name=org.freedesktop.Flatpak` 是 Flathub 审核中最可能被质疑的权限，
因为它在技术上允许应用在宿主机执行任意命令。即使本应用只调用内置中继，也需要
维护者在提交说明中亲自解释设计原因。可以在 PR 中使用这样的说明：

> 该权限用于在宿主机运行 KeyboardSee 内置的 Wayland 中继，使键盘/鼠标操作映射
> 窗口能够正确置顶。niri/KWin 会把 `zwlr_layer_shell_v1` 从沙盒客户端隐藏，没有
> 这个中继时叠加层无法保证置顶，会出现在普通窗口下面。中继是仓库内静态编译的
> 单一程序，只负责转发 Wayland 连接，不会执行用户提供的命令。

若审核不接受，备选方案是：

- 仅在原生包中保留 layer-shell 中继，Flathub 版退回普通置顶窗口；
- 或等待合成器/Flatpak 提供不需要宿主中继的 layer-shell 方案。

另外，Flathub 对 AI 生成内容和提交 PR 有明确政策。项目关于页已如实说明使用了 AI
辅助开发；提交 PR、权限说明和例外申请应由维护者本人撰写并披露，不要直接提交由
AI 生成的审核说明。
