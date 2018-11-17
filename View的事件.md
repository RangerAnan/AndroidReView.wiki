## 一、概念
getLeft：

getX:

getTranlsationX:

getRawX:

getScrollX:


## 二、滑动方式

## 三、弹性滑动
### 1.Scroller实现

### 2.动画实现 ValueAnimatior

### 3.使用handler延迟，不断scrollTo

## 四、事件分发
1.dispatchTouchEvent、onInterceptTouchEvent、onTouchEvent的关系

`
public boolean dispatchTouchEvent(MotionEvent ev) {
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

















































