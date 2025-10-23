<template>
  <view class="jump">
    <navigator
      url="../demo2/index"
      open-type="navigate"
      hover-class="navigator-hover">
      点我跳转到demo2学习
    </navigator>
  </view>
  <view class="content">
    <view
      class="row"
      hover-class="view-hover"
      :hover-stay-time="3000"
      :hover-stop-propagation="true">
      view标签的使用 hover-class作用就是鼠标点击换样式
      后者是鼠标离开样式保留时间，毫秒级别
      hover-stop-propagation="true"阻止事件冒泡，也就是点击子事件，不会触发父事件
    </view>
    <text class="row" selectable space="ensp">
      text文本标签 注意标签属性的用法 selectable 可以选中文本 space="ensp"
      是设置文本之间的间距，ensp是半角空格
    </text>
  </view>
  <!-- 横向scroll -->
  <scroll-view scroll-x class="scroll-x">
    <view class="scroll-item">
      横向滚动的每一项 注意view是块级元素，要么display处理，处理完还要不让他换行
    </view>
    <view class="scroll-item">
      横向滚动的每一项 注意view是块级元素，要么display处理，处理完还要不让他换行
    </view>
    <view class="scroll-item">
      横向滚动的每一项 注意view是块级元素，要么display处理，处理完还要不让他换行
    </view>
    <view class="scroll-item">
      横向滚动的每一项 注意view是块级元素，要么display处理，处理完还要不让他换行
    </view>
    <view class="scroll-item">
      横向滚动的每一项 注意view是块级元素，要么display处理，处理完还要不让他换行
    </view>
    <view class="scroll-item">
      横向滚动的每一项 注意view是块级元素，要么display处理，处理完还要不让他换行
    </view>
  </scroll-view>
  <!-- 轮播图 -->
  <swiper
    class="swiper"
    indicator-active-color="#fff"
    indicator-dots
    indicator-color="rgba(0,0,0,0.5)"
    circular
    vertical
    :duration="30"
    autoplay>
    <swiper-item>
      <image src="../../static/imgs/blank.png" mode="widthFix" />
    </swiper-item>
    <swiper-item>
      <image src="../../static/imgs/car.png" mode="widthFix" />
    </swiper-item>
    <swiper-item>
      <image src="../../static/imgs/logo.png" mode="widthFix" />
    </swiper-item>
  </swiper>
  <!-- 组件跳转  open-type="navigate"-->
  <view class="jump">
    <navigator url="../demo/index" hover-class="navigator-hover">
      点我跳转到demo页面当中
    </navigator>
  </view>

  <!-- 表单组件 -->
  <button size="default" type="primary" disabled>button按钮</button>
  <input
    v-model="text"
    type="text"
    confirm-type="search"
    :maxlength="10"
    show
    placeholder="请输入内容"
    placeholder-style="color:orange"
    placeholder-class="input-placeholder"
    @input="" />
  <!-- vue模板语法 -->
  <view class="jump">{{ num }}+人1</view>
  <!-- 练习使用 动态class属性 -->
  <view
    class="jump"
    :class="{ active: isActive }"
    @click="
      {
        {
          isActive = !isActive;
        }
      }
    ">
    v-bind 绑定class是否显示隐藏
  </view>
  <!-- 练习使用switch -->
  <view :style="{ backgroundColor: color }" @tap="changeColor">
    点我切换背景颜色
  </view>
  <switch @change="addLoading" />
  <button type="warn" :loading="load">加载按钮</button>
  <view v-if="false">星期1</view>
  <view v-if="true">星期2</view>
  <view v-if="false">星期3</view>
  <view v-if="false">星期5</view>
  <view v-if="false">星期6</view>
</template>

<script setup lang="ts">
import { ref } from "vue";
const text = ref("");
const num = ref(0);
const isActive = ref(true);
const color = ref("#ef4238");
const load = ref(false);
setInterval(() => {
  num.value++;
}, 2000);

function changeColor() {
  color.value = "#" + String(Math.random()).substring(3, 9);
}
function addLoading() {
  load.value = !load.value;
}
</script>

<style scoped lang="scss">
.content {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  padding: 20rpx;
  gap: 20rpx;

  .row {
    background-color: aquamarine;
    height: 200rpx;
  }
  .view-hover {
    background-color: skyblue;
  }
}

.scroll-x {
  padding: 20rpx;
  background-color: pink;
  width: 100%;
  height: 100rpx;
  white-space: nowrap;
  .scroll-item {
    display: inline-block;
    background-color: skyblue;
    height: 100%;
    margin: 10rpx 20rpx;
  }
}

.swiper {
  background-color: orange;
  height: 200rpx;
  width: 100%;
  padding: 10rpx;
  margin: 20rpx 0;

  swiper-item:nth-child(2n + 1) {
    background-color: aqua;
  }
  swiper-item:nth-child(2n) {
    background-color: palegoldenrod;
  }
  swiper-item image {
    width: 100%;
    height: 100%;
  }
}

.jump {
  width: 100%;
  background-color: skyblue;
  padding: 20rpx;
}

.active {
  margin-top: 10rpx;
  font-size: 18prx;
  color: beige;
}
</style>
