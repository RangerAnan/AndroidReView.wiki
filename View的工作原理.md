## 一、认识DectorView
![顶级View的结构   ](https://github.com/RangerAnan/AndroidReView/blob/master/image/view/DectorView结构.png)

## 二、MeasureSpec的含义
### 1.类的含义
MeasureSpec意为测量规格，包含SpecMode测试模式，和SpecSize测量大小。SpecMode分为三种模式：EXACTLY,AT_MOST,UNSPECIFIED.

### 2.对于View，其MeasureSpec由父容器的MeasureSpec和自身的LayoutParams共同决定。
（1）当View固定宽高时，不管父容器的MeasureSpec是什么，View的MeasureSpec都是精确模式。

（2）当View宽高是match_parent时，View的MeasureSpec与父容器的一致，大小是父容器的剩余空间。

（3）当View宽高是wrap_parent时，不管父容器是什么模式，View总是最大化模式，且大小不超过父容器的剩余空间。

