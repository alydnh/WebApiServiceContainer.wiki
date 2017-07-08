# 第一次上传GITHUB遇到的麻烦
## 问题：
本地用visual studio创建了解决方案，在GIT PULL origin master时出现 refusing to merge unrelated histories 错误
## 原因：
两个不同的项目，要把两个不同的项目合并
## 解决方法：
git pull origin master --allow-unrelated-histories