<template>
  <input type="text" v-model="firstName" />
  <input type="text" v-model="lastName" />
  全名: {{ firstName }}--{{ lastName }}
  <br />
  全名:{{ fullName }}
  <!-- 引入组件 -->
  <!-- <UserInfo :name="11" :url="url" />
  <UserInfo name="理想" :url="url" />
  <UserInfo name="Jerry" /> -->
  <UserInfo
    v-for="(item, index) in userInfo"
    :key="item.username"
    :obj="item" />

  <!-- 点击跳转到demo3和demo4页面 -->
  <navigator
    class="nav"
    url="../demo3/index"
    open-type="navigate"
    hover-class="navigator-hover">
    点我跳转到demo3页面
  </navigator>
  <navigator
    class="nav"
    url="../demo4/index"
    open-type="navigate"
    hover-class="navigator-hover">
    点我跳转到demo4页面
  </navigator>
</template>

<script setup>
import UserInfo from "@/components/UserInfo/UserInfo.vue";
import { ref, watch, computed } from "vue";
const firstName = ref("");
const lastName = ref("");
const url = ref("../../static/imgs/blank.png");
const fullName = computed(() => firstName.value + "--" + lastName.value);
watch(firstName, (newVal, oldVal) => {
  console.log(newVal, oldVal);
});

const userInfo = ref([
  { username: "张三", avatar: "../../static/imgs/blank.png" },
  { username: "李四", avatar: "../../static/imgs/bubble.png" },
  { username: "王五", avatar: "../../static/imgs/logo.png" },
]);
</script>

<style scoped lang="scss">
input {
  border: 1rpx solid #ccc;
  margin: 20rpx 10rpx;
}

.nav {
  height: 50rpx;
  background-color: skyblue;
  margin: 20rpx 0;
}
</style>
