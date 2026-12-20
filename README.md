# Script_platform

> 适用平台：macOS

脚本启动平台：通过 PySide2 界面选择脚本，并使用 `applescript` 调起 macOS 的「终端」(Terminal) 执行对应命令。

## 功能

- 下拉选择要启动的脚本（相册下载 / 文件搜索）。
- 界面提示所选脚本所需的系统平台。
- 点击「确认」后通过 AppleScript 在后台打开 Terminal 并执行对应 Python 脚本。

## 依赖

- Python 3
- PySide2
- applescript

仅支持 macOS，需要系统自带的 AppleScript 与 Terminal。

## 运行方式

在项目根目录执行：

```bash
python main.py
```

请从项目根目录启动，程序使用相对路径加载 `UI/脚本平台draft.ui`。

## 原仓库路径

`za2333333/ZA_Library` 的 `My_Case/Script_platform`

## 注意事项

- 仅适用于 macOS；其中的「文件搜索」选项指向 Windows 项目，在 macOS 上本身不可用。
- `main.py` 中硬编码了 `/Users/Github_Library/My_Case/...` 的脚本路径，移动到新仓库或更换电脑后，请按实际位置修改 `self.scritppath`。
- Terminal 调用的命令是 `python`，如本机使用 `python3` 或虚拟环境，请同步调整路径与解释器。
