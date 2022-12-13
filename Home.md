Welcome to the AndroidHandler wiki!

# 一、Handler的sendMessage和post的区别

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




