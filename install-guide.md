# LuduScript VSCode 扩展安装指南

## 方法一：本地安装（推荐）

1. **复制扩展文件夹**
   - 将整个 `vscode-extension` 文件夹复制到 VSCode 扩展目录：
   - Windows: `%USERPROFILE%\.vscode\extensions\`
   - macOS: `~/.vscode/extensions/`
   - Linux: `~/.vscode/extensions/`

2. **重命名文件夹**
   - 将文件夹重命名为: `luduscript-syntax-highlighting-1.0.0`

3. **重启 VSCode**
   - 完全关闭 VSCode 并重新启动

4. **验证安装**
   - 打开任意 `.gen` 或 `.lud` 文件
   - 检查右下角是否显示 "LuduScript" 语言模式
   - 验证语法高亮是否正常工作

## 方法二：使用 VSIX 包（需要先打包）

如果你想创建 VSIX 包进行分发：

1. **安装 vsce 工具**

   ```bash
   npm install -g vsce
   ```

2. **打包扩展**

   ```bash
   cd vscode-extension
   vsce package
   ```

3. **安装 VSIX 包**
   - 在 VSCode 中按 `Ctrl+Shift+P`
   - 输入 "Extensions: Install from VSIX..."
   - 选择生成的 `.vsix` 文件

## 测试语法高亮

使用提供的 `test-sample.gen` 文件来测试语法高亮效果：

- 关键字应该显示为蓝色（如 `if`, `for`, `obj`）
- 数据类型应该显示为绿色（如 `num`, `str`, `bool`）
- 字符串应该显示为橙色
- 数字应该显示为浅蓝色
- 注释应该显示为灰色
- 操作符应该有适当的颜色区分

## 故障排除

如果语法高亮不工作：

1. 确认文件扩展名是 `.gen` 或 `.lud`
2. 检查 VSCode 右下角的语言模式
3. 尝试手动设置语言模式为 "LuduScript"
4. 重启 VSCode
5. 检查扩展是否正确安装在扩展目录中
