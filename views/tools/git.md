~~~bash
创建远程分支
git checkout -b hou

远程没有分支，连接远程分支
git fetch

查看远程分支和本地分支连接状态
git fetch --prune

创建本地分支，但是不切换到此分支
git branch  hou

切换分支
git checkout 分支名

创建分支，并切换到此分支
git checkout -b hou

删除分支
git branch -d 分支名 （-D 强制删除）

将本地与远程分支连接起来
git branch --set-upstream-to=origin/<new_branch_name>  hou

撤销单个提交（撤销已上传的版本）
git revert <commit-hash>
~~~

### 工作实际流程

~~~bash
1.每次创建新分支之前，都要先更新主分支
2.通过命令行创建新分支是依赖当前分支的，所以要先切换到主分支，有正式的最新代码
3.使用三方工具可以不切换分支，指定依赖分支创建新分支

# 1. 切换到主分支， 更新代码
git checkout main
git pull origin main

# 2. 创建并切换到带文件夹的分支，在hou文件夹下创建hou-home分支
git checkout -b hou/hou-home

~~~



