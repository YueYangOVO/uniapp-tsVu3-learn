<template>
  <view class="content">
    <image class="avatar" :src="obj.avatar" mode="aspectFit" />
    <view class="username1">{{ myName }}</view>
  </view>
</template>

<script setup>
import { computed, defineProps } from "vue";
// const props = defineProps(["name", "url"]);
// const props = defineProps({
//   name: {
//     type: [String, Number],
//     default: "匿名",
//     required: false,
//   },
//   url: {
//     type: String,
//     default: "../../static/logo.png",
//     required: false,
//   },
// });
// const myName = computed(() => props.name + "@@@");
const props = defineProps({
  obj: {
    type: Object,
    default: {
      return: { username: "匿名", avatar: "../../static/logo.png" },
    },
  },
});

const myName = computed(() => props.obj.username + "--@@@");
</script>

<style lang="scss" scoped>
.content {
  width: 100%;
  height: 300rpx;
  background-color: grey;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  .avatar {
    width: 200rpx;
    height: 200rpx;
    border-radius: 50%;
  }
  .username1 {
    padding: 10rpx 0;
    color: ghostwhite;
  }
}
</style>
