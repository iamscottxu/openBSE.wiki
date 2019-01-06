## 描述
添加弹幕到弹幕列表。

由于弹幕在屏幕上出现过后，弹幕引擎将从列表中彻底删除此弹幕。所以，在改变播放进度时，可能需要先[清空弹幕列表](cleanBulletScreenList%EF%BC%88%E4%B8%AD%E6%96%87%EF%BC%89)，然后重新加载此播放进度以后的弹幕。
## 语法
```JavaScript
bulletScreenEngine.addBulletScreen(bulletScreen);
```
## 参数
#### **bulletScreen** [bulletScreen 结构](bulletScreen-%E7%BB%93%E6%9E%84)
> 单条弹幕数据
## 返回值
无