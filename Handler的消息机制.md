一、Message

public final class Message implements Parcelable {

    public int what;

    public int arg1;

    public int arg2;

    public Object obj;

    ......... // 省略

    //单链接指针
    Message next;
}

二、Handler
    
  1、  public final boolean sendMessage(@NonNull Message msg) {

        return sendMessageDelayed(msg, 0);
    }

  2、  public final boolean sendMessageDelayed(@NonNull Message msg, long delayMillis) {

        if (delayMillis < 0) {
            delayMillis = 0;
        }

        return sendMessageAtTime(msg, SystemClock.uptimeMillis() + delayMillis);
    }

  3、  public boolean sendMessageAtTime(@NonNull Message msg, long uptimeMillis) {

        MessageQueue queue = mQueue;

        if (queue == null) {
            RuntimeException e = new RuntimeException(
                    this + " sendMessageAtTime() called with no mQueue");
            Log.w("Looper", e.getMessage(), e);
            return false;
        }

        return enqueueMessage(queue, msg, uptimeMillis);
    }

  4、  private boolean enqueueMessage(@NonNull MessageQueue queue, @NonNull Message msg,
            long uptimeMillis) {

        msg.target = this;

        msg.workSourceUid = ThreadLocalWorkSource.getUid();

        if (mAsynchronous) {
            msg.setAsynchronous(true);
        }

        return queue.enqueueMessage(msg, uptimeMillis);
    }

三、 MessageQueue

          
       1、将消息放入队列 

       boolean enqueueMessage(Message msg, long when) {


        synchronized (this) {
            
           ......

            msg.markInUse();

            msg.when = when;

            Message p = mMessages;

            boolean needWake;

            // 首先有一个判断，将现在队列最前面的消息跟现在将要入队的消息的执行时间做对比，
           // 如果现在的消息时间在前面或者队列没消息，那就需要将现在这条消息直接插入到最前面。
           // p == null  队列为空
           // when == 0  消息没有延时
           // when < p.when  这条消息比mMessages的早
            if (p == null || when == 0 || when < p.when) {
                // New head, wake up the event queue if blocked.
                msg.next = p;

                mMessages = msg;

                needWake = mBlocked;

           // 队列有数据，并且非强制排在前面，并且此Message的执行时刻比Head的晚，将Message插入到队列中间。

            } else {
              
                needWake = mBlocked && p.target == null && msg.isAsynchronous();

                Message prev;

                //遍历找到消息要插入的位置
                for (;;) {
                    prev = p;
                    p = p.next;
                    if (p == null || when < p.when) {
                        break;
                    }
                    if (needWake && p.isAsynchronous()) {
                        needWake = false;
                    }
                }

                msg.next = p; 

                prev.next = msg;
            }

            // We can assume mPtr != 0 because mQuitting is false.
            if (needWake) {
                nativeWake(mPtr);
            }
        }
        return true;
    }








