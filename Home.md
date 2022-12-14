Welcome to the AndroidHandler wiki!

# 一、Handler机制

【参考】https://www.jianshu.com/p/0a94355963da

      https://blog.csdn.net/JMW1407/article/details/121966563

      https://juejin.cn/post/6933271311817015304


![image](https://user-images.githubusercontent.com/2321886/207497533-e30b8620-22bc-4be7-b7a7-d79f831577b5.png)

———————————————————————————————————————————————————————————————————————————

![image](https://user-images.githubusercontent.com/2321886/207501212-df744277-354d-4434-99c9-ab68d6cfbe37.png)

—————————————————————————————————————————————————————————————————————————————

使用Handler方式进行异步消息处理主要由Message，Handler，MessageQueue，Looper四部分组成：

（1）Message，线程之间传递的消息，用于不同线程之间的数据交互。Message中的what字段用来标记区分多个消息，arg1、arg2 字段用来传递int类型的数据，obj可以传递任意类型的字段。

（2）Handler，用于发送和处理消息。其中的sendMessage()用来发送消息，handleMessage()用于消息处理，进行相应的UI操作。

（3）MessageQueue，消息队列（先进先出），用于存放Handler发送的消息，一个线程只有一个消息队列。

（4）Looper，可以理解为消息队列的管理者，当发现MessageQueue中存在消息，Looper就会将消息传递到handleMessage()方法中，同样，一个线程只有一个Looper。


# 二、Handler的sendMessage和post的区别

参考：https://www.jianshu.com/p/43d6cd7b06f1

## （一）调用方式

/**
 * 接口：模拟接口请求或耗时操作，回调返回的情形数据
 */

interface MyCallback {
    void getData(int result);
}

/**
 * 模拟处理网络请求或耗时操作的类
 */

public class TreateTest {

    public void setMyCallback(MyCallback myCallback) {

        this.myCallback = myCallback;
    }

    MyCallback myCallback;

    public void treateSomthing(){

        SystemClock.sleep(5000);

        if(myCallback != null){

            myCallback.getData(5000);
        }
    }

}

//发起

private TreateTest treateTest = new TreateTest();

### 1、第一种方式

    private void treateHandler(){

        //loading

        tvTips.setText("sleep...");

        treateTest.setMyCallback(this);

        new Thread(){

            @Override
            public void run() {

                //耗时操作、联网请求等

                treateTest.treateSomthing();

            }
        }.start();

    }


   //回调方法

    @Override

    public void getData(int result) {

        //通知更新UI

        Message msg = new Message();

        msg.obj = result;

        msg.what = 0;

        handler.sendMessage(msg);

    }  

   //handler处理
    Handler handler = new Handler(){

        @Override
        public void handleMessage(@NonNull Message msg) {

            super.handleMessage(msg);

            int result = (int)msg.obj;

            tvTips.setText("醒了...你睡了 " + (result/1000) + " 秒");
        }
    }; 

### 2、第二种方式

private void treateHandler(){
        //loading
        tvTips.setText("sleep...");
        treateTest.setMyCallback(this);

        new Handler().post(new Runnable() {
            @Override
            public void run() {
                //耗时操作、联网请求等
                treateTest.treateSomthing();

            }
        });
    }

    @Override
    public void getData(int result) {
       //更新UI
       tvTips.setText("醒了...你睡了 " + (result/1000) + " 秒");
     
    }

## （二）源码

public final boolean post(Runnable r)

{

   return  sendMessageDelayed(getPostMessage(r), 0);

}

//获得了message实例，将r赋给callback,接下来还是和sendMessage一致的操作，进入sendMessageDelayed

 private static Message getPostMessage(Runnable r) {

    Message m = Message.obtain();

    m.callback = r;

    return m;
}

public final boolean sendMessageDelayed(Message msg, long delayMillis)
{
    if (delayMillis < 0) {

        delayMillis = 0;

    }

    return sendMessageAtTime(msg, SystemClock.uptimeMillis() + delayMillis);
}




