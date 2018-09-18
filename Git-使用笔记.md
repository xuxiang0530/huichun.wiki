git程序员的后悔药,coding必备良药..
# git 本地使用
git branch newbranch

git checkout newbranch

working.....

git add .             //空格+.代表目录下所有操作,可以指定文件或文件夹进行更新

git commit -m "此次更新的描述"

-----------------------------
1.
git checkout master

git merge newbranch

2.
git rebase master

1.命令是一个安全操作,但如果master很活跃,或多或少会污染你的分支历史

2.rebase是同步master状态,并把新分支代码增加在其之后的做法

------------------------------
git branch -d newbranch

ps:

git rebase master 会看不到提交历史

git rebase -i master可以避免此问题

下面复制了一个列子

git checkout feature

git rebase -i master

它会打开一个文本编辑器，显示所有将被移动的提交：

pick 33d5b7a Message for commit #1

pick 9480b3d Message for commit #2

pick 5c67e61 Message for commit #3

这个列表定义了 rebase 将被执行后分支会是什么样的。更改 pick 命令或者重新排序，这个分支的历史就能如你所愿了。比如说，如果第二个提交修复了第一个提交中的小问题，你可以用 fixup 命令把它们合到一个提交中：

pick 33d5b7a Message for commit #1

fixup 9480b3d Message for commit #2

pick 5c67e61 Message for commit #3

保存后关闭文件

-----------------------------------------
Rebase 的黄金法则
当你理解 rebase 是什么的时候，最重要的就是什么时候 不能 用 rebase。git rebase 的黄金法则便是，绝不要在公共的分支上使用它
同步两个 master 分支的唯一办法是把它们 merge 到一起，导致一个额外的合并提交和两堆包含同样更改的提交。不用说，这会让人非常困惑。

所以，在你运行 git rebase 之前，一定要问问你自己「有没有别人正在这个分支上工作？」。如果答案是肯定的，那么把你的爪子放回去，重新找到一个无害的方式（如 git revert）来提交你的更改。不然的话，你可以随心所欲地重写历史。

# git github远程仓库使用

//首先,你要有此次工作的链接,如果想方便的提交,需要注册你的ssh key

//生成key

ssh-keygen -t rsa -C "youremail@example.com"

//需要方便的使用,需要增加一些提交时的个人信息

git remote add <name> <url>

告诉Git你是谁

git config --global user.name "John Smith"

git config --global user.email john@example.com

选择你喜欢的文本编辑器

git config --global core.editor vim

添加一些快捷方式(别名)

git config --global xux.st status

git config --global xux.co checkout

git config --global xux.br branch

git config --global xux.up rebase

git config --global xux.ci commit

---------------------------------------------
git clone <remote or url>   //第一次

git pull                    //非第一次

git pull --rebase origin    //如果本地有更改,+上rebase可以让本地更改放在远程提交后面

-------------------------

git branch newbranch

git checkout newbranch

working....

git add .

git commit -m "清楚的描述"

git checkout master

git merge newbranch

git push

--------------------------------------------
//git pull解释
git fetch <remote>      //拉取远程分支到本地

git branch -r           //看看有哪些分支,看到有origin/master,想把它并入本地master,然后就

git checkout master

git log origin/master

git merge origin/master

以上命令可以用pull命令一次完成..

git pull <remote> master origin/master


//一条危险的命令,强行推送...

git push --force

//做了一些变化,需要更新其他状态做工作,应该使用stash命令

git stash