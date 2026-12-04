### 使仓库可检测语言扩展到 `MarkDown` 等文本文件

添加 `.gitattributes` 文件，写入以下内容

```gitattributes
*.md linguist-detectable=true
*.md linguist-documentation=false
```
