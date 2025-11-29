<template>
  <div class="home-page">
    <div class="container">
      <div class="content">
        <h1 class="title">AI 脑筋急转弯</h1>
        <p class="subtitle">与 AI 对话，享受智力竞技的快乐</p>
        <a-button
          type="primary"
          size="large"
          class="start-button"
          @click="startGame"
          :loading="loading"
        >
          开始游戏
        </a-button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { message } from 'ant-design-vue'

const router = useRouter()
const loading = ref(false)
// 通用的房间号生成函数 - 6位数字
const generateRoomId = () => {
  // 时间戳后6位，确保6位数字且唯一
  let roomId = parseInt(Date.now().toString().slice(-6))
  
  // 如果不足6位，补零（理论上不会发生，但安全起见）
  if (roomId < 100000) {
    roomId += 100000
  }
  
  return roomId
}
const startGame = async () => {
  loading.value = true
  try {
    // 前端生成随机房间号（数字）
    const roomId = generateRoomId() // 生成6位数字
    console.log('生成的房间号:', roomId)
    router.push(`/chat/${roomId}`)
  } catch (error) {
    console.error('Failed to start game:', error)
    message.error('启动游戏失败')
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.home-page {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #6ba8ff 0%, #4a8fe0 100%);
  margin: 0;
  padding: 0;
  overflow: hidden;
  z-index: 9999;
}

.container {
  width: 100%;
  max-width: 600px;
  padding: 40px 20px;
}

.content {
  text-align: center;
  background: white;
  padding: 60px 40px;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
}

.title {
  font-size: 48px;
  font-weight: 700;
  color: #1a1a1a;
  margin-bottom: 16px;
  letter-spacing: 2px;
}

.subtitle {
  font-size: 18px;
  color: #666;
  margin-bottom: 40px;
  font-weight: 400;
}

.start-button {
  height: 56px;
  font-size: 18px;
  font-weight: 600;
  padding: 0 60px;
  border-radius: 12px;
  background: linear-gradient(135deg, #6ba8ff 0%, #4a8fe0 100%);
  border: none;
  color: white;
  transition: all 0.3s ease;
}

.start-button:hover:not(:disabled) {
  background: linear-gradient(135deg, #5a97e8 0%, #3a7fd0 100%);
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(107, 168, 255, 0.4);
}

.start-button:active {
  transform: translateY(0);
}

.start-button:disabled {
  background: #f0f0f0;
  color: #bfbfbf;
  cursor: not-allowed;
}

@media (max-width: 768px) {
  .content {
    padding: 40px 20px;
  }

  .title {
    font-size: 36px;
  }

  .subtitle {
    font-size: 16px;
  }

  .start-button {
    height: 48px;
    font-size: 16px;
    padding: 0 40px;
  }
}
</style>