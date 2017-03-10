git add test.html #只提交当前目录的test.html文件到本地git仓库（虽然文件在这个目录，但是如果不提交的话就不在本地的Git仓库，之后就不能和远程仓库进行数据交互）

git add . #就可以把所有内容添加到索引库中，注意后面有个点

git commit -m "注释内容" #提交索引库中的内容；-m是参数，表示注释内容，主要用来记录此次操作

git push -u origin master