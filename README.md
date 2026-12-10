# if you stay 汉化补丁

《[if you stay](https://store.steampowered.com/app/4437140/)》（YukimiSoft，2026）的简繁英三语汉化补丁。

## 使用方法

1. 下载 `ifyoustay_chinese_patch.zip`
2. 解压到游戏根目录（`ifyoustay` 文件夹，与 `ifyoustay.exe` 同级），会合并出 `game/tl/chinese/`
3. 启动游戏，自动进入简体中文；想用英文/繁體可在设置里切换

## 当前版本：v1.3.1（2026-12-10）

修复两处漏翻（外部排查发现，简繁各 2 处）：

- scene4：`I never thought it sounded depressing before?` —— “depressing”英文残留 →
  “我从前没觉得它这么**压抑**啊？”
- scene6：`though I couldn't see where all the holes were` —— “though”英文残留 →
  “……已经开始撕裂，**不过**我看不出破洞都在哪儿。”

其余内容与 v1.3 相同。

## v1.3（2026-12-10）

**三语切换：English / 简体 / 繁體**，并修复 v1.2 实测暴露的问题：

- 语言选择屏新增 **English** 选项，随时可切回英文原版（字体、界面全部还原）
- **修复“汉化不完全”的真正根因**：v1.1 增量合并的 36 条译文挂在了 `translate chinese xxx_1:`
  链式块上，而游戏运行时按无后缀 ID 查表（`lookup_translate` 无 `_1` 回退），这些译文从未生效过。
  本次经运行时探针审计（2126 个对话节点）定位后，将 36 块改名为无后缀 ID，全量接通
- **修复后记（afterword）区漏翻**：13 条藏在前一行是 `nvl clear` 的组合块里，
  旧扫描器盲区；按旧版语气补翻（作者签名 Yasmine 保留原文）
- **括号修复**：原文 script.rpy:278-281 四行 `[[MIKA]]` 是原版笔误（显示 `[MIKA]]`），
  译文统一为干净的 `[美佳]`，与全篇人名括号一致
- 语言选择屏 UI 文案改为英文源串 + `_( )` 三语翻译对，英文模式下不再泄漏中文/豆腐块；
  英文模式开机时显式 `renpy.change_language(None)`（`preferences.language` 跨会话持久）
- 恢复原版选项菜单的 **Mika's Room** 按钮（v1.2 屏幕覆盖时误删）
- 验证：compile 通过、lint 双树各 4264 块、运行时探针缺失审计 0/2126、
  实机截图三语主菜单与语言选择屏全部正确渲染

## v1.2（2026-12-06）

新增**简繁双语言**，可在游戏内切换：

- 设置菜单（主菜单"选项"或游戏内 ESC"选项"）新增**语言**按钮 → 简体 / 繁體
- 切换后游戏整体重启生效（与本作壁纸切换同一机制），选择存入 `persistent.patch_language`，下次启动自动保持
- 繁体基于现有简中翻译，用 OpenCC `s2twp`（台湾用语本地化：影片/字型/存檔等）整体转换，人名、磁带编号、特殊符号不误伤
- 繁体树 `tl/chinese_t/` 使用 Fusion Pixel 12px 繁体字重（同 OFL 协议）；简繁各自使用对应字重
- "易读字体"选项简繁两种语言下都接线为微软雅黑（msyh.ttc 自含繁体字形，两种语言共用）
- 验证：compile 通过、lint 双树各 4264 块无新增警告、实机探针验证双语言注册与开机分支、log 无异常

## v1.1（2026-12-05）

对应游戏版本更新（2026-11 月末的英文原文校对修订）：

- 通过 Ren'Py `translate` 增量合并，旧版全部翻译保留
- 新版修订的 29 条链式块（`_1`/`_2`/`_3` 后缀）全部翻译：
  - 16 条原文仅为语法修正（`with with`→`with` 等），沿用旧译文
  - 9 条句子重构，按旧译文适配
  - 4 条全新台词（含 scene5 美佳梦境独白），按旧版语气与译名新翻
- `font_override.rpy` 的 `init 1000` 修正为 `init 999`（合法范围 -999~999）
- **补录返回确认框文案**（v1.1 首包漏翻，用户实测发现）：游戏在 `init python` 里裸赋值
  `layout.MAIN_MENU = "Are you sure you want to return?"`，未套 `_( )` 的字符串扫描器提不到、
  tl 骨架里没有这条 old/new，增量合并不会覆盖到——手工补录进 `screens/popup_screens.rpy`，
  `translate chinese strings` 块运行时按字符串内容查（确认屏 `label _(message)`），已用
  `renpy.translate_string` 探针验证四条确认文案全部命中中文
- .rpyc 由游戏自带 Ren'Py 8.5.3 解释器重新编译，版本一致
- 验证：compile 通过、lint 无新增警告、dialogue dump 2127 行含 3 万+ 中文字符、
  旧译名体系不变（美佳/文子/加布里埃拉）、人名英文残留为零

## 特性（沿自 v1.0）

- **全量汉化**：主剧本、全部结局分支、选项、UI 菜单、bonus 房间与画廊（简繁双语）
- **缝合怪像素字体**（[Fusion Pixel 12px](https://github.com/TakWolf/fusion-pixel-font)，OFL 协议）——与原作 PC-98 位风一致
- 设置中的**易读字体**选项在中文下切换为微软雅黑（原版切换 Atkinson 会导致中文全部方块；v1.2 起简繁两种语言下都生效）
- 人名：Mika → 美佳、Fumiko → 文子、Gabrielle → 加布里埃拉；制作组人名与曲目名保留英文

## 备注

- 游戏本体免费，去 Steam 页面获取：https://store.steampowered.com/app/4437140/
- 原作全年龄向；Steam 页面标注含粗口及（未直接展示的）暴力、家暴、恐同描写
- 字体遵循 OFL 开源协议；翻译仅供学习交流，游戏版权归 YukimiSoft 所有
