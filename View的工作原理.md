## 一、认识DectorView
![顶级View的结构   ](https://github.com/RangerAnan/AndroidReView/blob/master/image/view/DectorView结构.png)

## 二、MeasureSpec的含义
### 1.类的含义
MeasureSpec意为测量规格，包含SpecMode测试模式，和SpecSize测量大小。SpecMode分为三种模式：EXACTLY,AT_MOST,UNSPECIFIED.

### 2.对于View，其MeasureSpec由父容器的MeasureSpec和自身的LayoutParams共同决定。
（1）当View固定宽高时，不管父容器的MeasureSpec是什么，View的MeasureSpec都是精确模式。

（2）当View宽高是match_parent时，View的MeasureSpec与父容器的一致，大小是父容器的剩余空间。

（3）当View宽高是wrap_parent时，不管父容器是什么模式，View总是最大化模式，且大小不超过父容器的剩余空间。


## 三、onMeasure--> onLayout --> onDraw
### 1.getMeasuredWidth与getWidth的区别
getMeasuredWidth形成于onMeasure方法中，getWidth形成于onLayout中。绝大部分情况，两者相等。特殊情况下不等：
比如：

（1）重写了其中View的layout方法，导致最终宽高比测量宽高大100px
`public void layout(int l,int t,int r,int b){
   super.layout(l,t,r+100,b);
}`

（2）某些情况下，View需要多次测量才能确定自己的宽高，，因此在前几次测量中，可能会与最终宽高不一致。最终来说，还是一致的。







