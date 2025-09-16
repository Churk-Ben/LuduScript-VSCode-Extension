# LuduScript Syntax Highlighting

这是一个为 LuduScript 语言提供语法高亮的 VSCode 扩展。

## 功能特性

- 🎨 **语法高亮**: 为 LuduScript 提供类似 Lua 风格的语法高亮
- 📝 **智能缩进**: 自动处理代码块的缩进
- 🔧 **括号匹配**: 自动匹配和关闭括号
- 💬 **注释支持**: 支持单行注释 (`//`)

## 支持的文件扩展名

- `.gen` - LuduScript 文件
- `.lud` - LuduScript 文件

## 语法高亮特性

### 关键字

- 控制流: `if`, `elif`, `else`, `for`, `break`, `continue`
- 对象创建: `obj`

### 数据类型

- `num` - 数值类型
- `str` - 字符串类型  
- `bool` - 布尔类型

### 字面量

- 数值: `123`, `45.67`
- 字符串: `"Hello World"`
- 布尔值: `true`, `false`

### 操作符

- 算术: `+`, `-`, `*`, `/`, `%`
- 比较: `==`, `!=`, `<`, `>`, `<=`, `>=`
- 逻辑: `&&`, `||`, `!`

## 安装方法

1. 将此扩展文件夹复制到 VSCode 扩展目录
2. 重启 VSCode
3. 打开 `.gen` 或 `.lud` 文件即可享受语法高亮

## 开发

如需修改语法高亮规则，请编辑 `syntaxes/luduscript.tmLanguage.json` 文件。

## 许可证

[Apache 2.0 License](LICENSE)
