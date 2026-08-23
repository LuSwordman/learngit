# learngit

官方网站 → [https://liaoxuefeng.com](https://liaoxuefeng.com)

Git教程 → [https://liaoxuefeng.com/books/git/](https://liaoxuefeng.com/books/git/)

PDF下载 → [https://dl.lxf.sh/pdf/](https://dl.lxf.sh/pdf/)

Gitignore在线生成工具 → [https://michaelliao.github.io/gitignore-online-generator/](https://michaelliao.github.io/gitignore-online-generator/)

此仓库用于测试Pull Request，推送请使用UTF-8编码。

推送格式：

1. 按日期放入文件夹；(Put in a folder by date)

2. 使用英文文件名；(Use English file name)

3. 扩展名为`.txt`或`.md`。(Refer .txt or .md)



# Git 项目首次上传 GitHub

```bash
git init
# 初始化 Git 仓库
# 作用：让当前项目目录变成一个 Git 仓库

git add .
# 将当前目录下的所有文件添加到暂存区
# . 表示当前目录及其所有子目录

git commit -m "init"
# 将暂存区的内容提交到本地 Git 仓库
# -m 后面是本次提交的说明

git branch -M main
# 将当前分支强制重命名为 main
# GitHub 目前通常默认使用 main 作为主分支

git remote add origin https://github.com/LuSwordman/JavaBasic.git
# 添加远程仓库
# origin：远程仓库的别名
# 后面的 URL：GitHub 仓库地址
# 注意：这一步只是建立远程仓库地址映射，还没有上传代码

git push -u origin main
# 将本地 main 分支推送到远程 origin 的 main 分支
# -u：建立本地 main 与远程 origin/main 的跟踪关系
# 建立关系后，以后直接执行 git push 即可
