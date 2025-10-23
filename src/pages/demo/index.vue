<template>
  <swiper indicator-dots autoplay circular>
    <swiper-item v-for="item in pictures" :key="item.id">
      <image :src="item.url" mode="aspectFill" />
    </swiper-item>
  </swiper>
  <view class="goods">
    <view class="goods-item" v-for="item in goods" :key="item.id">
      <span>{{ item.name }}</span>
      <span>{{ item.price }}</span>
      <span @click="removeGoods(item.id)">删除</span>
    </view>
  </view>
  <!-- 练习输入框获取焦点 失去焦点 -->
  <view class="out">
    <input
      class="ipt"
      @focus="isActive = false"
      @blur="isActive = true"
      v-model="iptVal"
      placeholder="请输入商品名称" />
    <image
      class="pic"
      :class="{ active: isActive }"
      src="../../static/chicken.gif"
      mode="scaleToFill" />
  </view>

  <!-- 近期热梗 -->
  <view class="title">近期热梗</view>
  <view class="list">
    <checkbox-group @change="">
      <view class="content" v-for="(item, index) in hotList" :key="item.id">
        <view>{{ index + 1 }}.</view>
        <view>{{ item.title }}</view>
        <view>
          <icon type="clear" :size="23" @click="deleteItem(item.id)" />
        </view>
      </view>
    </checkbox-group>
  </view>
  <view class="total">共{{ total }}条热梗</view>
  <view class="out-input">
    <input
      v-model="titleVal"
      placeholder="请输入热梗..."
      class="input-css"
      @keydown.enter="addItem"
      placeholder-class="input-placeholder" />
    <view class="add" @click="addItem">发布</view>
    <view>选中</view>
  </view>
</template>

<script setup>
import { ref } from "vue";
const pictures = ref([
  {
    id: "1",
    url: "https://pcapi-xiaotuxian-front-devtest.itheima.net/miniapp/uploads/goods_preview_1.jpg",
  },
  {
    id: "2",
    url: "https://pcapi-xiaotuxian-front-devtest.itheima.net/miniapp/uploads/goods_preview_2.jpg",
  },
  {
    id: "3",
    url: "https://pcapi-xiaotuxian-front-devtest.itheima.net/miniapp/uploads/goods_preview_3.jpg",
  },
  {
    id: "4",
    url: "https://pcapi-xiaotuxian-front-devtest.itheima.net/miniapp/uploads/goods_preview_4.jpg",
  },
  {
    id: "5",
    url: "https://pcapi-xiaotuxian-front-devtest.itheima.net/miniapp/uploads/goods_preview_5.jpg",
  },
]);
const goods = ref([
  { id: 1, name: "小米", price: 3000 },
  { id: 2, name: "华为", price: 4000 },
  { id: 3, name: "oppo", price: 5000 },
  { id: 4, name: "魅族", price: 6000 },
]);
const iptVal = ref("");
const isActive = ref(true);
//近期热梗列表
const hotList = ref([
  { id: 1, title: "刚满19岁" },
  { id: 2, title: "我不吃牛肉" },
  { id: 3, title: "遥遥领先" },
  { id: 4, title: "哪里贵了" },
]);
const total = ref(hotList.value.length);
const titleVal = ref("");

function removeGoods(id) {
  goods.value = goods.value.filter((item) => item.id !== id);
}
//删除按钮
function deleteItem(id) {
  hotList.value = hotList.value.filter((item) => item.id !== id);
}
//添加评论
function addItem() {
  //添加评论 生成随机id
  const id = Math.random().toString(36).substring(2);
  //添加评论 到列表
  hotList.value.push({ id, title: titleVal.value });
  //清空输入框
  titleVal.value = "";
  //更新评论总数
  total.value = hotList.value.length;
}
</script>

<style scoped lang="scss">
swiper {
  width: 100%;
  margin: 20rpx;
  background-color: skyblue;

  image {
    width: 100%;
  }
}

.goods {
  background-color: pink;
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  gap: 20rpx;
  // 将通配的 view
  .goods-item {
    width: 100%;
    display: flex; // 生效：用于两端布局的基础
    justify-content: space-between;
    align-items: center;

    span:nth-child(1) {
      margin-right: 30rpx;
    }
    span:nth-child(2) {
      flex: 1;
    }
  }
}

.out {
  width: 100%;
  background-color: skyblue;
  height: 120rpx;
  padding: 20rpx;
  position: relative;

  .ipt {
    margin-top: 40rpx;
    border: 1px solid #ccc;
    position: relative;
    z-index: 3;
    height: 45rpx;
    width: 90%;
    background-color: aliceblue;
    transition: all 0.3s ease;
  }
  .pic {
    width: 24px;
    height: 24px;
    position: absolute;
    top: 8rpx;
    right: 190rpx;
    z-index: 1;
  }
  .pic.active {
    top: 60rpx;
  }
}

.title {
  font-size: 40rpx;
  margin: 30rpx;
}

.list {
  background-color: antiquewhite;
  padding: 10rpx;
  display: flex;
  flex-direction: column;
  gap: 20rpx;
  .content {
    margin: 10rpx 20rpx;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: skyblue;

    view:nth-child(2) {
      flex: 1;
      margin-left: 40rpx;
    }
  }
}

.total {
  background-color: bisque;
  margin: 20rpx auto;
  text-align: center;
  color: #000;
}

.out-input {
  display: flex;
  background-color: #ccc;
  padding: 30rpx 40rpx 20rpx;
  margin-bottom: 300rpx;

  .input-css {
    border: 1px solid #000;
    border-radius: 10rpx;
    height: 70rpx;
  }
  .input-placeholder {
    font-size: 30rpx;
    margin-left: 15rpx;
  }
  .add {
    background-color: skyblue;
    height: 70rpx;
    line-height: 70rpx;
    text-align: center;
    width: 150rpx;
    margin-left: 20rpx;
    border-radius: 10rpx;
  }
}
</style>
