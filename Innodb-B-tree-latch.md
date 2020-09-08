### 5.6
#### read
S lock index
iterator B-tree to find leaf page
X lock page
unlock index

#### write
如果不需要更改B-tree结构，和read加锁步骤相同
如果需要更改B-tree结构
```
S lock index
iterator B-tree to find leaf page
X lock page
unlock index
X lock index # B-tree结构可能发生变化，不允许其他访问
X lock page, left page, right page
X lock parent page
page split
unlock parent page
unlock page, left page, right page
unlock index
```
### 8.0
SX lock，修改意向锁，和S lock不冲突，和X lock冲突，和 SX lock冲突
加锁代表有修改意向，真正要修改时升级成X lock
#### read
和5.6 类似，只是增加了 non-leaf page lock
可以把 non-leaf page 理解成一棵子树的 跟节点，那么这个 non-leaf page lock 可以理解成 index lock
其余操作和5.6 一样，只对 leaf page加X锁，上面的节点加 S 锁
#### write
乐观插入，即不用修改B-tree，和 read流程相同
如果乐观插入失败
```
SX lock index
X lock page, left page, right page
X lock parent page
page split
unlock parent page
unlock page, left page, right page
unlock index
```
SX lock不阻塞read，只需要在B-tree修改处加 X lock
