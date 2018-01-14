Let's start from the client I use, this works only on windows, it's called tortoisegit: https://tortoisegit.org/

First we clone the repository:

![](http://www.sebaslab.com/wp-content/uploads/2018/01/tortoise1.png)

Note that the **recursive **option must be set to false (usually true by default). If you don't do this, you will get duplicate files and therefore compiling errors. I may find a better solution in future to solve this issue.

![](http://www.sebaslab.com/wp-content/uploads/2018/01/tortoise2.png)

Then it's time to update the submodules:

![](http://www.sebaslab.com/wp-content/uploads/2018/01/tortoise3.png)
![](http://www.sebaslab.com/wp-content/uploads/2018/01/tortoise4.png)

and that's it, now you have the repository without duplicated files.