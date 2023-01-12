参考：https://www.jianshu.com/p/9d7037382f9b

     https://blog.csdn.net/zengsidou/article/details/113781544

     https://www.zhihu.com/question/34652589

**MessageQueue并没有真正实现一个单链接的数据结构，而是在Message增加了next指针，然后MessageQueue实现了enqueueMessage和next方法。**

## 一、Message

public final class Message implements Parcelable {

    public int what;

    public int arg1;

    public int arg2;

    public Object obj;

    Handler target;

    ......... // 省略

    //单链接指针
    Message next;
}

## 二、Handler
    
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

   2、取出消息的方法

       Message next() {
   
        final long ptr = mPtr;

        if (ptr == 0) {
            return null;
        }

        int pendingIdleHandlerCount = -1; // -1 only during first iteration
        int nextPollTimeoutMillis = 0;

        for (;;) {

            if (nextPollTimeoutMillis != 0) {
                Binder.flushPendingCommands();
            }

            nativePollOnce(ptr, nextPollTimeoutMillis);

            synchronized (this) {

                final long now = SystemClock.uptimeMillis();

                Message prevMsg = null;

                Message msg = mMessages;

                if (msg != null && msg.target == null) {

                    // Stalled by a barrier.  Find the next asynchronous message in the queue.

                    do {
                        prevMsg = msg;
                        msg = msg.next;
                    } while (msg != null && !msg.isAsynchronous());
                }
                if (msg != null) {
                    if (now < msg.when) {
                        // Next message is not ready.  Set a timeout to wake up when it is ready.
                       // 现在的时间小于消息的执行时间，说明时间还没到，设置下次唤醒的时间
                        nextPollTimeoutMillis = (int) Math.min(msg.when - now, Integer.MAX_VALUE);
                    } else {
                        // Got a message.
                        //取出消息交给Handler处理
                        mBlocked = false;
                        if (prevMsg != null) {
                            prevMsg.next = msg.next;
                        } else {
                            mMessages = msg.next;
                        }
                        msg.next = null;
                        if (DEBUG) Log.v(TAG, "Returning message: " + msg);
                        msg.markInUse();
                        return msg;
                    }
                } else {
                    // No more messages.
                    nextPollTimeoutMillis = -1;
                }

                // Process the quit message now that all pending messages have been handled.
                if (mQuitting) {
                    dispose();
                    return null;
                }

                if (pendingIdleHandlerCount < 0
                        && (mMessages == null || now < mMessages.when)) {
                    pendingIdleHandlerCount = mIdleHandlers.size();
                }
                if (pendingIdleHandlerCount <= 0) {
                    // No idle handlers to run.  Loop and wait some more.
                    mBlocked = true;
                    continue;
                }

                if (mPendingIdleHandlers == null) {
                    mPendingIdleHandlers = new IdleHandler[Math.max(pendingIdleHandlerCount, 4)];
                }
                mPendingIdleHandlers = mIdleHandlers.toArray(mPendingIdleHandlers);
            }

            for (int i = 0; i < pendingIdleHandlerCount; i++) {
                final IdleHandler idler = mPendingIdleHandlers[i];
                mPendingIdleHandlers[i] = null; // release the reference to the handler

                boolean keep = false;
                try {
                    keep = idler.queueIdle();
                } catch (Throwable t) {
                    Log.wtf(TAG, "IdleHandler threw exception", t);
                }

                if (!keep) {
                    synchronized (this) {
                        mIdleHandlers.remove(idler);
                    }
                }
            }

            pendingIdleHandlerCount = 0;

            // While calling an idle handler, a new message could have been delivered
            // so go back and look again for a pending message without waiting.
            nextPollTimeoutMillis = 0;
        }
    }


3、退出方法

    void quit(boolean safe) {
        //主线程mQuitAllowed是false，不允许退出
        if (!mQuitAllowed) {
            throw new IllegalStateException("Main thread not allowed to quit.");
        }

        synchronized (this) {
            if (mQuitting) {
                return;
            }
            mQuitting = true;

            if (safe) {
                removeAllFutureMessagesLocked();
            } else {
                removeAllMessagesLocked();
            }

            // We can assume mPtr != 0 because mQuitting was previously false.
            nativeWake(mPtr);
        }
    }

三、Looper

1、主线程的Looper已经在ActivityThread类中创建并且运行

    public static void main(String[] args) {
        // ...
        Looper.prepareMainLooper();
        Looper.loop();
        throw new RuntimeException("Main thread loop unexpectedly exited");
    }

   public static void prepareMainLooper() {

        //主线程Looper不能退出，quit方法会报错
        prepare(false);

        synchronized (Looper.class) {
            if (sMainLooper != null) {
                throw new IllegalStateException("The main Looper has already been prepared.");
            }
            sMainLooper = myLooper();
        }
    }

   public void quit() {
        mQueue.quit(false);
    }



2、子线程需要自己创建Looper，并运行

（1）私有构造

private Looper(boolean quitAllowed) {

    //初始化MessageQueue
    mQueue = new MessageQueue(quitAllowed);

    mThread = Thread.currentThread();
}

（2）使用prepare方法创建Looper

private static void prepare(boolean quitAllowed) {

    if (sThreadLocal.get() != null) {

        throw new RuntimeException("Only one Looper may be created per thread");
    }

    sThreadLocal.set(new Looper(quitAllowed));
}

（3）使用looper方法使Looper跑起来。不断的从消息队列获取消息，然后分发给对应的handler处理

 public static void loop() {

    final Looper me = myLooper();
    ......
    final MessageQueue queue = me.mQueue;
    ......
   // for 循环一直在运行

    for (;;) {

        // 如果消息队列没有msg，就会阻塞在下面这句，直到消息返回

        Message msg = queue.next(); // might block

        if (msg == null) {
            // No message indicates that the message queue is quitting.
            return;
        }
        ......
        // 从消息队列获得消息，分发给对应的handler，这里target就是handler对象
        msg.target.dispatchMessage(msg);
        .......
    }
}

**Android中为什么主线程不会因为Looper.loop()里的死循环卡死？**

主线程的MessageQueue没有消息时，便阻塞在loop的queue.next()中的nativePollOnce()方法里，此时主线程会释放CPU资源进入休眠状态，

直到下个消息到达或者有事务发生，通过往pi[pe管道]写端写入数据来唤醒主线程工作。

这里采用的epoll机制，是一种IO[多路复用]机制，可以同时监控多个描述符，当某个描述符就绪(读或写就绪)，则立刻通知相应程序进行读或写操作，

本质同步I/O，即读写是阻塞的。 

所以说，主线程大多数时候都是处于休眠状态，并不会消耗大量CPU资源。



