## 一、概念
getLeft、getX、getTranlsationX的含义
![位置概念](https://github.com/RangerAnan/AndroidReView/blob/master/image/view/transationX含义.png       )

getRawX:与原点的绝对坐标

getScrollX:滑动距离，从左向右滑动为负


## 二、滑动方式

## 三、弹性滑动
### 1.Scroller实现

### 2.动画实现 ValueAnimatior

### 3.使用handler延迟，不断scrollTo

## 四、事件分发
1.dispatchTouchEvent、onInterceptTouchEvent、onTouchEvent的关系

`public boolean dispatchTouchEvent(MotionEvent ev) {
  boolean consume=false;
  if(onInterceptTouchEvent(ev)){
    consume=onTouchEvent(ev);
 }else{
    consume=child.dispatchTouchEvent(ev);
 }
 return consume;
}
`

2.事件分发的流程图

![事件分发](https://github.com/RangerAnan/AndroidReView/blob/master/image/view/事件分发.png       )


3.特殊事件：mOnTouchListener

若View设置了mOnTouchListener,则onTouch会被调用，然而它的onTouchEvent不会被调用。换句话说，onTouch会屏蔽onTouchEvent.


## 五、滑动冲突












































