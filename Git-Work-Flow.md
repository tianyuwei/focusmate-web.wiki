#### Git 代码提交规范流程 ：
---
1. 在自己的本地创建一个特性分支。`username` 建议使用Git上的用户名，`foobar` 当前开发的功能名称，`01` 自定义编号。
```
   git branch username/foobar-feature-01
```

2. checkout 到1中创建的特性分支上
```
   git checkout username/foobar-feature-01
```

3. 在自己的特性分支上编写代码提交代码。完成一定工作量，建议将该分支Push到远端 https://github.com/tianyuwei/focusmate-web.git
```
   git push -u origin username/awesome-feature-01
```

4. 当编码完成并且测试通过，去web上，为这个分支创建一个`Merge Request`，写一些描述，提交这个merge requst。

5. 最后，可由相应的Leader Review你的提交，通过则合并进`master`；否则提出修改意见。在没有被合并进master分支前，你可以继续在 username/awesome-feature-01 提交并push。

#### 写在最后：
---
-   Merge Request 被合并后，你在本地需要做的是：
```
         $ git checkout master #切换到主分支
```
```
         $ git fetch origin  #从远程获取最新版本到本地
```
```
         $ git merge --ff-only origin/master  #快速式合并
```

-   此时就可以重复上面的`1~5`步骤了。
-   关于本地的原来那个分支 (上面例子中是 username/awesome-feature-01) 一般选择删掉 (git branch -d username/awesome-feature-01)。

#### 进阶普及：
---
* 为了阅读者能更深刻地理解这个流程，可以了解Git官方的《Git 分支 - 分支的新建与合并》这篇文章，链接如下：
  https://git-scm.com/book/zh/v1/Git-%E5%88%86%E6%94%AF-%E5%88%86%E6%94%AF%E7%9A%84%E6%96%B0%E5%BB%BA%E4%B8%8E%E5%90%88%E5%B9%B6#遇到冲突时的分支合并

* 查看本地分支
```
   git branch
```

* 查看远程分支
```
   git branch -r
```

* 查看所有分支
```
   git branch -a
```
