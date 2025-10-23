<template>
  <LyyLayout>
    <template #header>demo3头部替换内容 </template>
    <template #main>
      <view class="slot-main"> 哈哈哈 </view>
    </template>
    <template #footer>底部替换内容</template>
  </LyyLayout>
  <SendMsgToParent @send="onSend" @change="onChange" />
  <view class="box" :style="{ backgroundColor: color, fontSize: size + 'rpx' }">
    num:{{ num }}
    <br />
    iptVal:{{ iptVal }}
  </view>
</template>

<script setup>
import LyyLayout from "@/components/lyy-Layout/lyy-Layout.vue";
import SendMsgToParent from "@/components/SendMsg-ToParent/SendMsg-ToParent.vue";
import { ref } from "vue";
const num = ref(0);
const color = ref("#c0c");
const iptVal = ref("");
const size = ref(12);
function onSend(e) {
  console.log(e);
  num.value = e;
  color.value = "#" + String(num.value).substring(3, 9);
}

function onChange(e) {
  console.log(e);
  iptVal.value = e.detail.value;
  size.value = iptVal.value;
}
</script>

<style scoped>
.slot-main {
  height: 500rpx;
  background-color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
}

.box {
  width: 100%;
  height: 200rpx;
  background: skyblue;
}
</style>
