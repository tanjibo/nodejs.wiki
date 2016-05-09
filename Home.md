# # 使用git 在本地创建一个项目的过程
* * mkdir ~/hello-world
* * cd ~/hello-world
* * git init 
* * touch README
* * git add README
* * git commit -m 'first-commit'
* * git remote add origin git@github.com:tanjibo/nodejs
* * git push -u origin master

***


***
# # 使用git 在本地创建一个项目的过程
git clone git@github.com:tanjibo/nodejs.git

***
＃＃ 其他git用法
* 1. 查看分支：git branch
* 2. 创建分支：git branch <name>
* 3. 切换分支：git checkout <name>
* 4. 创建＋切换分支：git checkout －b <name>
* 5. 合并某分支到当前分支：git  merge <name>
删除分支： git branch -d <name>