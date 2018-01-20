# Android onTouchEvent

Required video you should watch! : https://www.youtube.com/watch?v=SYoN-OvdZ3M <br />
(Android onTouchEvent Part 1)

[[https://github.com/DanielWorld/SoftwareTech/blob/master/Home/Android/onTouchEvent/onTouchEvent_1.jpg|alt=pointers]]

## How Android Handles Touches
* Each user touch event is wrapped up as MotionEvent
* Describe user's current action
  * ACTION_DOWN
  * ACTION_UP
  * ACTION_MOVE
  * ACTION_POINTER_DOWN
  * ACTION_POINTER_UP
  * ACTION_CANCEL
* Event metadata included
  * Touch location
  * Number of pointers (fingers)
  * Event time
* A 'gesture' is defined as begining with ACTION_DOWN and ending with ACTION_UP

[[https://github.com/DanielWorld/SoftwareTech/blob/master/Home/Android/onTouchEvent/onTouchEvent_2.jpg]]
***

* <a href="https://developer.android.com/reference/android/app/Activity.html#dispatchTouchEvent(android.view.MotionEvent)">Activity.dispatchTouchEvent()</a>
  * Always first to be called
  * Sends event to root view attached to Window
  * <a href="https://developer.android.com/reference/android/app/Activity.html#dispatchTouchEvent(android.view.MotionEvent)">onTouchEvent()</a>
    * Called if no views consume the event
    * Always last to be called
* <a href="https://developer.android.com/reference/android/view/View.html#dispatchTouchEvent(android.view.MotionEvent)">View.dispatchTouchEvent()</a>
  * Sends event to listener first, if exists
    * <a href="https://developer.android.com/reference/android/view/View.OnTouchListener.html#onTouch(android.view.View, android.view.MotionEvent)">View.OnTouchListener.onTouch()</a>
   * If not consumed, processes touch itself
     * <a href="https://developer.android.com/reference/android/view/View.html#onTouchEvent(android.view.MotionEvent)">View.onTouchEvent()</a>

[[https://github.com/DanielWorld/SoftwareTech/blob/master/Home/Android/onTouchEvent/onTouchEvent_3.jpg]]
[[https://github.com/DanielWorld/SoftwareTech/blob/master/Home/Android/onTouchEvent/onTouchEvent_4.jpg]]
## How a ViewGroup's simple dispatchTouch looks like?
```java
public boolean dispatchTouchEvent(MotionEvent ev) {
    if (!onInterceptTouchEvent()) {
        for (int i = children.size(); i >= 0; i--){
            if (children.get(i).dispatchTouchEvent(ev))
                return true;
        }
        return super.dispatchTouchEvent(ev);
    }
}
```
[[https://github.com/DanielWorld/SoftwareTech/blob/master/Home/Android/onTouchEvent/onTouchEvent_6.jpg]]
[[https://github.com/DanielWorld/SoftwareTech/blob/master/Home/Android/onTouchEvent/onTouchEvent_5.jpg]]