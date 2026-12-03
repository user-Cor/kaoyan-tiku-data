# 考研题库数据

从 catalog.json 查找书籍，books/ 下每行一题（UTF-8 JSONL）。内容包含网站在用的题号、章节、OCR/题干、选项、已确认答案，以及题图和解析图链接。标准答案待复核时保留空值。题图和解析图链接指向原网站。

本数据仓库仅收录题目数据，资料来源按书籍和题号标识。

## 题图和解析图下载

实际图片文件已完整上传到 [GitHub Releases](https://github.com/user-Cor/kaoyan-tiku-data/releases/tag/images-2026-12-03)，共 22628 张，分成 26 个 ZIP。

查看 [image-index.json](image-index.json) 可按题目图片的 `assets/…` 路径查所属压缩包及 SHA-256。解压时保留 `assets/` 目录结构。JSONL 仍提供可直接打开的单张题图链接。
