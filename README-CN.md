# markdown2mm

Markdown 转 Freeplane 思维导图格式 (.mm) 的 Python 工具。

## 功能特性

- 将 Markdown 层级结构转换为 Freeplane 思维导图
- 完全兼容 Freeplane（无"未知软件"警告）
- 无需额外依赖，单文件即用
- 支持自动批量转换

## Markdown 格式要求

支持以下 Markdown 结构：

```markdown
# 根节点标题

## 分支 1

- 子节点 1.1
- 子节点 1.2
  - 子节点 1.2.1

## 分支 2

- 子节点 2.1
- 子节点 2.2
```

### 规则说明

| Markdown 格式 | 思维导图层级 |
|---------------|--------------|
| `#` | 根节点 |
| `##` | 主分支 |
| `- `（无缩进） | 子分支 |
| `  - `（2空格） | 子节点 |
| `    - `（4空格） | 孙节点 |
| ... | 支持无限层级 |

## 安装

无需安装额外依赖，Python 3.6+ 即可运行。

```bash
git clone https://github.com/yangzhiyao/markdown2mm.git
cd markdown2mm
```

## 使用方法

### 自动转换

将 `.md` 文件放在 `md2mm.py` 同目录下，直接运行：

```bash
python md2mm.py
```

工具会自动查找并转换目录下的第一个 `.md` 文件。

### 指定文件

```bash
python md2mm.py "你的文档.md"
```

生成的 `.mm` 文件会输出到同目录下。

### 示例

输入 `example.md`：

```markdown
# 项目规划

## 第一阶段

- 需求分析
- 设计评审
  - UI 设计
  - 架构设计

## 第二阶段

- 开发
- 测试
```

运行：

```bash
python md2mm.py example.md
```

输出：`example.mm`（可直接用 Freeplane 打开）

## 许可证

MIT
