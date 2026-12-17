# 魔然 Rime 輸入方案
只复制当前分支的git命令，不过会新建一个子文件夹。

```
git clone --single-branch --branch moran git@github.com:tonghejiao/rime_wan_xiang.git
```
不新建文件夹的命令，不过前提是当前文件夹是空的，否则会执行失败。

```
git clone --single-branch --branch moran git@github.com:tonghejiao/rime_wan_xiang.git .
```
只复制当前分支，并且浅拷贝。

```
git clone --single-branch --branch moran --depth 1 git@github.com:tonghejiao/rime_wan_xiang.git
```
删除无用的文件。

```
rm -rf etc README-en.md
```