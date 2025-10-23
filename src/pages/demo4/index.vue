<template>
  <LyyLayout ref="child" />
  <button @click="changeCount">点击修改子组件count的值</button>
  <view>{{ child.myname }}</view> ---{{ child.bob }}
</template>

<script setup>
import LyyLayout from "@/components/lyy-Layout/lyy-Layout.vue";
import { onMounted, ref } from "vue";
//接收子组件defineExpose传递过来的值 注意只有组件挂载后才能接收
const child = ref();

function changeCount() {
  //子组件内写好函数后，在父组件直接调用该函数即可
  child.value.updateCount();
}

onMounted(() => {
  console.log(child.value);
});
</script>

<style scoped></style>
