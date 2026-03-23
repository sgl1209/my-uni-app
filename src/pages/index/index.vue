<template>
  <view class="page">
    <!-- 顶部：微信昵称 + 头像（通过 uni.getUserProfile 获取） -->
    <view class="top-bar">
      <!--
        差异点说明：
        - 小程序原生：通常用 {{ }} 绑定数据、wx:for 之类指令
        - uni-app(Vue3)：推荐用 :src / v-for / @click 等 Vue/uni-app 写法
        这里我们在“打卡列表”模块按你的要求保留 wx:for；顶部保持 uni-app(Vue) 语法。
      -->
      <image class="avatar" :src="userInfo.avatarUrl" mode="aspectFill"></image>
      <view class="nick-area">
        <text class="nick">{{ userInfo.nickName }}</text>
        <text class="sub">好友打卡进行中</text>
      </view>
    </view>

    <!-- 中间：好友打卡模块（wx:for 渲染打卡列表） -->
    <view class="section-title">好友打卡</view>

    <view class="list">
      <!-- #ifdef MP-WEIXIN -->
      <!--
        小程序差异点：
        - Vue：v-for="item in list" :key="item.id"
        - 微信小程序模板：wx:for="{{list}}"、通过 {{item.xxx}} 取值（注意：在 uni-app Vue3 运行时里可能无法建立 item 作用域，容易触发运行时报错）
      -->
      <view v-if="checkins.length">
        <!-- 兼容：用 Vue v-for 确保 item 在渲染作用域中定义 -->
        <view v-for="item in checkins" :key="item.id" class="card">
          <view class="card-row">
            <text class="card-name">{{ item.nickname }}</text>
            <text class="card-time">{{ item.time }}</text>
          </view>
          <text class="card-text">{{ item.text }}</text>
        </view>
      </view>

      <view v-else class="empty">暂无打卡，快来添加吧！</view>
      <!-- #endif -->

      <!-- #ifndef MP-WEIXIN -->
      <!-- 非微信小程序平台：用 Vue 的 v-for 兜底（避免模板指令不兼容） -->
      <view v-if="checkins.length">
        <view v-for="it in checkins" :key="it.id" class="card">
          <view class="card-row">
            <text class="card-name">{{ it.nickname }}</text>
            <text class="card-time">{{ it.time }}</text>
          </view>
          <text class="card-text">{{ it.text }}</text>
        </view>
      </view>

      <view v-else class="empty">暂无打卡，快来添加吧！</view>
      <!-- #endif -->
    </view>

    <!-- 底部：添加打卡按钮（点击弹出输入框） -->
    <view class="bottom">
      <button class="add-btn" type="primary" @click="onAddCheckin">添加打卡</button>
      <button class="manage-btn" type="default" @click="goToFileManager">
        进入文件管理
      </button>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'
import { onShow } from '@dcloudio/uni-app'

const userInfo = ref({
  // uni.getUserProfile 成功后写入 nickName / avatarUrl
  nickName: '微信昵称',
  avatarUrl: '/static/logo.png',
})

const profileLoaded = ref(false)

const checkins = ref([
  { id: 1, nickname: '张三', time: '09:15', text: '早起打卡，今天也要加油！' },
  { id: 2, nickname: '李四', time: '10:30', text: '完成任务一：自习 30 分钟。' },
  { id: 3, nickname: '王五', time: '12:05', text: '午间拉伸打卡，舒服！' },
])

const pad2 = (n) => String(n).padStart(2, '0')
const formatTime = (d) => `${pad2(d.getHours())}:${pad2(d.getMinutes())}`

const fetchProfile = () => {
  if (profileLoaded.value) return
  uni.getUserProfile({
    desc: '用于展示我的昵称和头像',
    success: (res) => {
      const info = res?.userInfo || {}
      userInfo.value.nickName = info.nickName || userInfo.value.nickName
      userInfo.value.avatarUrl = info.avatarUrl || userInfo.value.avatarUrl
      profileLoaded.value = true
    },
    fail: () => {
      // 用户拒绝授权时保持默认文案
    },
  })
}

onShow(() => {
  // 进入页面时拉取一次；你也可以根据实际需求改成按需拉取
  fetchProfile()
})

const onAddCheckin = () => {
  uni.showModal({
    title: '添加打卡',
    editable: true,
    placeholderText: '请输入你的打卡内容...',
    confirmText: '添加',
    cancelText: '取消',
    success: (res) => {
      if (!res.confirm) return

      const text = (res.content || '').trim()
      if (!text) {
        uni.showToast({ title: '请输入内容', icon: 'none' })
        return
      }

      const now = new Date()
      const newItem = {
        id: Date.now(),
        nickname: userInfo.value.nickName || '我',
        time: formatTime(now),
        text,
      }

      checkins.value.unshift(newItem)
    },
  })
}

const goToFileManager = () => {
  uni.navigateTo({
    url: '/pages/file-manager/file-manager',
  })
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  padding: 24rpx;
  background: #f7f8fa;
}

.top-bar {
  display: flex;
  align-items: center;
  gap: 18rpx;
  padding: 18rpx 18rpx;
  background: #ffffff;
  border-radius: 16rpx;
}

.avatar {
  width: 96rpx;
  height: 96rpx;
  border-radius: 50%;
  background: #eaeaea;
}

.nick-area {
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.nick {
  font-size: 32rpx;
  font-weight: 600;
  color: #222;
}

.sub {
  font-size: 24rpx;
  color: #888;
}

.section-title {
  margin-top: 28rpx;
  margin-bottom: 16rpx;
  font-size: 30rpx;
  font-weight: 600;
  color: #111;
}

.list {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 14rpx;
}

.card {
  background: #ffffff;
  border-radius: 16rpx;
  padding: 18rpx;
  box-shadow: 0 2rpx 10rpx rgba(0, 0, 0, 0.04);
}

.card-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10rpx;
}

.card-name {
  font-size: 28rpx;
  font-weight: 600;
  color: #111;
}

.card-time {
  font-size: 22rpx;
  color: #999;
}

.card-text {
  font-size: 26rpx;
  color: #333;
  line-height: 1.5;
}

.empty {
  margin-top: 40rpx;
  text-align: center;
  font-size: 26rpx;
  color: #999;
}

.bottom {
  padding-top: 18rpx;
  display: flex;
  flex-direction: column;
  gap: 14rpx;
}

.add-btn {
  width: 100%;
  border-radius: 18rpx;
}

.manage-btn {
  width: 100%;
  border-radius: 18rpx;
}
</style>
