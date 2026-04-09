# Alfred Workflow: Open in VS Code

用 Alfred 一键在 VS Code 中打开 Finder 选中的文件夹。

## 使用

1. Finder 中选中文件夹
2. `⌘ Space` 唤出 Alfred
3. 输入 `code` → 回车

## 安装

1. Alfred Preferences → Workflows → **+** → **Blank Workflow**
2. 右键画布 → **Inputs** → **Keyword**
    - Keyword: `code`
    - Argument: **No Argument**
3. 右键画布 → **Actions** → **Run Script**
    - Language: `/bin/zsh`
    - Script:
        ```bash
        folder=$(osascript <<'EOF'
        tell application "Finder"
            set sel to selection
            if (count of sel) > 0 then
                set theItem to item 1 of sel
                if class of theItem is folder then
                    return POSIX path of (theItem as alias)
                else
                    return POSIX path of ((container of theItem) as alias)
                end if
            else
                return POSIX path of (insertion location as alias)
            end if
        end tell
        EOF
        )
        open -a "Visual Studio Code" "$folder"
        ```
4. 连接 **Keyword** → **Run Script**

## 依赖

- [Alfred](https://www.alfredapp.com/) + Powerpack
- [Visual Studio Code](https://code.visualstudio.com/)
