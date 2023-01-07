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








