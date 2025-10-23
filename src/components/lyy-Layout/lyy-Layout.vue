<template>
  <view class="content">
    <view class="header">
      <slot name="header">默认显示顶部</slot>
    </view>
    <view class="main">
      <slot name="main">默认main部分</slot>
    </view>
    <view class="footer">
      <slot name="footer">默认底部区域</slot>
    </view>
    <view class="son-box">子组件count: {{ count }}</view>
  </view>
</template>

<script setup lang="ts">
import { ref } from "vue";
const count = ref(0);
const bob = ref("hei");
const updateCount = function () {
  count.value++;
};
//向父组件传递一些东西， 通过组件ref参数获取
defineExpose({
  updateCount,
  myname: "YueYang",
  bob,
});
</script>

<style lang="scss" scoped>
.content {
  width: 100%;
  display: flex;
  flex-direction: column;
  .header {
    width: 100%;
    height: 100rpx;
    background-color: orange;
  }

  .main {
    width: 100%;
    background-color: skyblue;
  }
  .footer {
    width: 100%;
    height: 100rpx;
    background-color: greenyellow;
  }
}

.son-box {
  height: 80rpx;
  background-color: orange;
}
</style>
