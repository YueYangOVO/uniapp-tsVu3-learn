<template>
  <!-- <button @click="$emit('send', Math.random())">点我向父组件传递数据</button> -->
  <button @click="onClick">点我向父组件传递数据</button>
  <input type="number" class="input-box" v-model="iptVal" @input="hasInput" />
</template>

<script lang="ts" setup>
import { ref } from "vue";
//声明send事件
const emit = defineEmits(["send", "change"]);
const iptVal = ref("");

//当点击button按钮时 创建send事件
function onClick() {
  emit("send", Math.random());
}

//当用户输入内容时 创建change事件，向父组件传递输入的值
function hasInput(e) {
  emit("change", e);
}
</script>

<style lang="scss" scoped>
.input-box {
  margin: 30rpx 0;
  height: 50rpx;
  border: 1px solid #ccc;
}
</style>
