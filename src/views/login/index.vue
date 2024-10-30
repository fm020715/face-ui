<template>
  <div>
    <div class="login">
    </div>


    <!--登录中间块-->
    <div class="login-mid">

      <!--
      @date:2024-10-30
      新版本方式
      初次加载的时候，需要加载资源，确保你网络正常
      -->

      <div class="login-mid-top">
        <div class="shadow-top-left"></div>
        <div class="shadow-top-right"></div>
      </div>

      <div class="login-mid-mid" ref="effet"></div>

      <div class="login-mid-bot">
        <div class="shadow-bot-left"></div>
        <div class="shadow-bot-right"></div>
      </div>

      <!--
        旧代码于2024-10-30注释，全部采用最新方式调用
        如果新版本有任何问题，可以切换为旧版本
      -->
<!--      <div class="login-mid-top">-->
<!--        <div class="shadow-top-left"></div>-->
<!--        <div class="shadow-top-right"></div>-->
<!--      </div>-->
<!--      <div class="login-mid-mid">-->

<!--        &lt;!&ndash;捕获人脸区域&ndash;&gt;-->
<!--        <div class="videoCamera-canvasCamera">-->
<!--              <video-->
<!--                  id="videoCamera"-->
<!--                  :width="videoWidth"-->
<!--                  :height="videoHeight"-->
<!--                  autoplay-->
<!--              ></video>-->
<!--              <canvas-->
<!--                  style="display: none"-->
<!--                  id="canvasCamera"-->
<!--                  :width="videoWidth"-->
<!--                  :height="videoHeight"-->
<!--              ></canvas>-->

<!--          &lt;!&ndash;人脸特效区域&ndash;&gt;-->
<!--          <div v-if="faceImgState" class="face-special-effects-2"></div>-->
<!--          <div v-else class="face-special-effects"></div>-->

<!--        </div>-->

<!--        &lt;!&ndash;按钮区域&ndash;&gt;-->
<!--        <div class="face-btn">-->
<!--          <button @click="faceVef()">{{faceImgState?'正在识别中...':'开始识别'}}</button>-->
<!--        </div>-->

<!--        &lt;!&ndash;消息区域&ndash;&gt;-->
<!--        <div class="msg">-->
<!--            <div class="server-msg">{{msg}}</div>-->
<!--            <div class="welcome">Welcome to face recognition</div>-->
<!--        </div>-->

<!--      </div>-->
<!--      <div class="login-mid-bot">-->
<!--        <div class="shadow-bot-left"></div>-->
<!--        <div class="shadow-bot-right"></div>-->
<!--      </div>-->


    </div>


  </div>

</template>
<script>
import $camera from '../../camera/index.js'
export default {
  data() {
    return {
      videoWidth: 200,
      videoHeight: 200,
      msg:'',
      faceImgState:false,
      faceOption:{}
    };
  },
  mounted() {

    // 旧版调用方式
    // this.faceOption = $camera.getCamera({
    //   videoWidth: 200,
    //   videoHeight: 200,
    //   thisCancas: null,
    //   thisContext: null,
    //   thisVideo: null,
    //   canvasId:'canvasCamera',
    //   videoId:'videoCamera'
    // });

    /**
     * 新版本如：2024-10-30更新
     * 如新版本调用过程中有任何问题，可切换旧版本
     * 注意新版本会使用indexdb来换成相关资源文件，
     * 初次加载比较慢
     * 官网地址：https://faceeffet.com/
     */

    // 新版本调用方式
    // 新版本一共4种模式，人脸登录，人脸添加，睡眠检查，人脸打卡，更多有意思的参数可查看官网
    this.$faceEffet.init({
      el: this.$refs.effet,
      callBack: this.callBack
    })

  },
  beforeDestroy(){
    if (this.$faceEffet){
      // 当页面销毁时，需要关闭
      this.$faceEffet.close();
    }
  },
  methods: {
    // 新版本调用后端
    callBack(data){
      if (data.progressMessage === 'success'){ // 判断阶段是否成功
        let array = data.base64Array;
        if (!data.base64Array || data.base64Array.length === 0){
          return;
        }
        Promise.all(data.base64Array).then((base64Strings) => {
          // base64Strings 是一个人脸图片数组
          // 这个是模拟请求后端接口，请切换你自己的请求接口
          this.$http.post('/face/vef',{imageBase:base64Strings[0]}).then(res=>{
            if (res.data.code === 200){
              // 登录成功
              this.$faceEffet.close();
              localStorage.setItem("face_token",res.data.token);
              localStorage.setItem("username",res.data.name);
              this.$message.success(res.data.msg)
              this.$router.push("/home")
            }else if (res.data.code === 201) {
              // 初始化人脸
              this.$faceEffet.restart()
              this.$message.success(res.data.msg)
            }else {
              // 登录失败 重启人脸容器，开始新的一轮验证
              this.$faceEffet.restart()
              this.$message.error(res.data.msg)
            }
          })
        }).catch((error) => {
          console.error("Error resolving promises:", error);
        });
      }
    },

    // 旧版本调用后端
    faceVef(){
      // 开始绘制图片
      let imageBase = $camera.draw(this.faceOption)
      if (this.faceImgState){
        return
      }
      this.faceImgState = true
      if (imageBase === '' || imageBase === null || imageBase === undefined){
        this.$message.error("图片数据为空")
      }else {
        this.$http.post("/face/vef",{imageBase}).then(res =>{
          console.log(res)
          this.faceImgState = false
          // 跳转首页
          if (res.data.code === 200){
            // 关闭摄像头
            this.faceOption.thisVideo.srcObject.getTracks()[0].stop();
            localStorage.setItem("face_token",res.data.token);
            localStorage.setItem("username",res.data.name);
            this.$message.success(res.data.msg)
            this.$router.push("/home")
          }
          if (res.data.code === 201){
            this.$message.success(res.data.msg)
          }
        },onerror =>{
          this.faceImgState = false
        })
      }
    }
  },
};
</script>
<style>
@import "./index.css";
</style>
