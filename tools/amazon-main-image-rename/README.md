# 拾玖说跨境AI - 亚马逊主图批量命名 v1.2

![工具总览](assets/main-overview.png)

## 下载

下载并使用：

[`拾玖说跨境AI_亚马逊主图批量命名_v1.2.exe`](./拾玖说跨境AI_亚马逊主图批量命名_v1.2.exe)

## 命名规则

![主图命名规则](assets/main-rule.png)

按图片目录中的文件名自然排序处理：

| 顺序 | 输出文件名 |
| --- | --- |
| 第 1 张 | `ASIN.MAIN.jpg` |
| 第 2 张 | `ASIN.PT01.jpg` |
| 第 3 张 | `ASIN.PT02.jpg` |
| 第 N 张 | `ASIN.PTxx.jpg` |

示例：

```text
B0XXXXXXXX.MAIN.jpg
B0XXXXXXXX.PT01.jpg
B0XXXXXXXX.PT02.jpg
```

## 使用方法

1. 把 exe 复制到需要处理的图片文件夹。
2. 双击运行 exe。
3. 输入产品 ASIN 后回车。
4. 工具会自动重命名图片，并生成 `ASIN.zip`。
5. 完成后可选择 `1 退出` 或 `2 撤回`。

## 功能说明

- 自动读取剪贴板中 `B0` 开头、总长度 10 位的 ASIN。
- 支持真实格式为 JPG/JPEG/PNG 的图片。
- 输出统一为 `.jpg`。
- 如果文件后缀和真实图片格式不一致，会用红色文字提醒。
- zip 压缩包内不包含文件夹。
- 撤回记录和备份文件保存在图片目录下的 `temp` 文件夹。

## 使用环境

- Windows 10 / Windows 11
- 不需要联网
- 不需要安装 Python / Node
- 不需要 PowerShell 脚本权限

## 注意事项

- 建议每个图片目录只放本次要处理的图片和一个工具 exe。
- 不要手动删除 `temp` 文件夹，否则可能无法撤回。
- 如果图片目录路径特别深，仍可能触发 Windows 路径长度限制，建议把图片目录放浅一点。

作者：Blues拾玖  
品牌：拾玖说跨境AI
