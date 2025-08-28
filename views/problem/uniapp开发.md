### uniapp开发部分

##### 1.常见的页面传参

~~~
描述：点击进入下个页面，进行选择并且带出数据返回

const prePage = ()=>{
	let pages = getCurrentPages();
	let prePage = pages[pages.length - 2];
	// #ifdef H5
	return prePage;
	// #endif
	return prePage.$vm;
}
Vue.prototype.$prompt = {msg, json, prePage};

解决：getCurrentPages方法返回一个路由数组，减2是上个页面

子页面给父页面的 this.query赋值
this.$prompt.prePage().query.pickerId = item.id;
~~~

##### 2.更新版本提示下载更新

~~~
### 调取接口，比较最新版本与本地版本是否一致

version() {
            let url = 'app/getAndroidVersion';
            this.$api.post({
                url: url,//获取更新
            }).then((res) => {
                //#ifdef APP-PLUS
                // console.log('版本数据',res)
                if (res.data.code === ResponseStatus.OK) {
                    this.verData = res.data.result;
                    
                    //更新内容
                    if (this.verData.content) {
                        this.content = this.verData.content.split("_");
                    }
                   	//获取手机环境
                    if (plus.os.name === 'iOS') {
                        /* if (plus.runtime.version != data.ios_version) {
                         openUrl = data.ios;
                         version=data.ios_version;
                         } */
                        this.$prompt.msg(this.i18n.common.iosPleasegoto);
                    } else {
                        //安卓
                        plus.runtime.getProperty(plus.runtime.appid, inf => {
                            let version = inf.versionCode;
                            this.versionMsg = parseInt(version)
                            if (version < this.verData.versionNumber) {
                                this.isUpdate = true;  
                            } else {
                                this.$prompt.msg('已经是最新版本 ' + version);
                            }
                        });
                    }
                }
                //#endif
            }).catch((err) => {
                uni.hideLoading();
            })
        },
~~~

下载方法

~~~
 download() {
		//创建下载连接，返回带有下载完成路径的回调
            let dtask = plus.downloader.createDownload(this.verData.downloadLink, {}, (d, status) => {
                if (status == 200) {
 // plus.runtime.install 安装apk安装包                   		plus.runtime.install(plus.io.convertLocalFileSystemURL(d.filename), {}, {}, function (error) {
                        uni.showToast({
                            title: this.i18n.common.installationFailed,
                            mask: false,
                            duration: 1500
                        });
                    })
                } else {
                    uni.showToast({
                        title: this.i18n.common.updateFailed,
                        mask: false,
                        duration: 1500
                    });
                }
            });

            try {
                dtask.start();
                // 监听 下载状态
                dtask.addEventListener('statechanged', (task) => {
                    switch (task.state) {
                        case 1:
                            this.downloadingState = '准备下载'
                            break;
                        case 2:
                            this.downloadingState = '下载进度'
                            break;
                        case 3:
                        	//进度条
                            this.progress = parseInt(
                                (parseFloat(task.downloadedSize) /
                                    parseFloat(task.totalSize)) *
                                100
                            );
                            break;
                        case 4:
                            this.$emit('callBack');
                            this.downloadingState = ''
                            this.progress = 0;
                            break;
                    }
                });
            } catch (err) {
                this.$emit('callBack');
                uni.showToast({
                    title: this.i18n.common.updateFailed,
                    mask: false,
                    duration: 1500
                });
            }
        }
~~~



##### 3.同步流程里面写类似uni.showModal的带回调的弹窗




##### 4.长按语音识别



##### 5.webWork实用案例，优化性能，降低阻塞



##### 6.给设备加提示音

```
方法一
const upload = ()=>{
  let _this = this
  const innerAudioContext2 = uni.createInnerAudioContext();
  innerAudioContext2.autoplay = true;
  innerAudioContext2.src = "/static/mp3/upload.mp3";
  innerAudioContext2.onError((res) => {
    //如果音频没有正常播放
    console.log(res.errCode);
  })
  innerAudioContext2.onStop((res)=>{
      innerAudioContext2.destroy()
  })
  innerAudioContext2.onEnded((res)=>{
      innerAudioContext2.destroy()
  })
}

// 方法二，待验证
const sound = new Audio('/static/audio/intercept.mp3');
sound.volume = 1.0; // 设置音量（0.0 ~ 1.0）
sound.play()
```

##### 7.onload调用时机

~~~
页面首次打开✅ 调用页面创建并加载时触发
页面从其他页面返回（非刷新）❌ 不调用
使用 uni.navigateBack 返回时不触发
通过 uni.redirectTo 打开当前页面✅ 调用页面重新加载
通过 uni.reLaunch 重新启动应用✅ 调用页面被重新加载
真机热更新或 HMR（H5 端）❌ 不调用页面未重新加载

传参会调用onload方法，但不会重新加载vue文件
~~~