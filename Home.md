# AiyaEffectsSDK Lite 版集成说明
 [ ![Download](https://api.bintray.com/packages/doggycoder/maven/AiyaEffectsSDK-Lite/images/download.svg) ](https://bintray.com/doggycoder/maven/AiyaEffectsSDK-Lite/_latestVersion)
## 功能说明
AiyaEffectsSDK Lite版仅仅提供特效动画渲染的功能，相比完整版，没有美颜、3D渲染、脸萌等功能。但是相对完整版来说，Lite版本库大小会小很多，而且兼容性比完整版更广。

## 集成步骤
1. 导入Module
AiyaEffectsSDK Lite版现在已加入Jcenter。
```gradle
compile 'com.aiyaapp.aiya:AiyaEffectsSDK-Lite:v3.3.0'
```

2. 初始化
同完整版一样，精简版也需要进入官网根据applicationId申请appKey，然后在使用时，传入appKey以完成初始化。
```java
final ActionObserver observer=new ActionObserver() {
        @Override
        public void onAction(Event event) {
            if(event.eventType== Event.RESOURCE_FAILED){
                Log.e("resource failed");
                AiyaEffects.getInstance().unRegisterObserver(this);
            }else if(event.eventType== Event.RESOURCE_READY){
                Log.e("resource ready");
            }else if(event.eventType== Event.INIT_FAILED){
                Log.e("init failed");
                Toast.makeText(LoadActivity.this, "注册失败，请检查网络", Toast.LENGTH_SHORT).show();
                AiyaEffects.getInstance().unRegisterObserver(this);
            }else if(event.eventType== Event.INIT_SUCCESS){
                Log.e("init success");
                AiyaEffects.getInstance().unRegisterObserver(this);
            }
        }
    };
AiyaEffects.getInstance().registerObserver(observer);
AiyaEffects.getInstance().init(LoadActivity.this,"your app key");
```

3. 使用AnimEffectTextureView播放特效
同使用普通的View一样，AnimEffectTextureView可以在Java中创建，也可以通过xml加入到布局中。
以在xml中添加为例，在布局中加入AnimEffectTextureView，然后在Java代码中获取该AnimEffectTextureView实例后，需要在当前Activity或者Fragment中的生命周期方法中加入AnimEffectTextureView的生命周期方法：
```java
@Override
protected void onResume() {
    super.onResume();
    if(mEffectView!=null){
       mEffectView.onResume();
    }
}

@Override
protected void onPause() {
    super.onPause();
    if (mEffectView!=null){
        mEffectView.onPause();
    }
}
```

展示特效，调用：
```java
//effect为特效的json文件路径
mEffectView.setEffect(effect);
```


## 其他

1. AiyaEffectsSDK Lite版使用了ijkplayer中的ffmpeg库，如果目标项目中存在ffmpeg库，可将AiyaEffectsSDKLite库中的ffmpeg及fdk-aac库删除，并删除AiyaCameraJni文件中加载这两个库的代码。
2. AnimEffectTextureView还提供了`setAnimListener`方法来设置监听器，用来监听特效播放完成。用户也可以利用此监听器实现判断特效播放是否有卡顿的功能。

