<script setup>
import { ref, onUnmounted } from 'vue'
import viteLogo from './assets/vite.svg'
import heroImg from './assets/hero.png'
import vueLogo from './assets/vue.svg'

const count = ref(0)

const GAS_URL = '你的_GAS_部署網址';
const courseCode = ref(''); 
const teacherData = ref(null);
const isConnecting = ref(false);
const studentName = ref(''); // 建議預設為空，引導輸入
const hasResponded = ref(false); // 用於鎖定搶答按鈕，防止重複提交
let pollingTimer = null;

// 封裝 Fetch 邏輯以便複用
async function updateStatus() {
  try {
    const response = await fetch(`${GAS_URL}?email=${encodeURIComponent(courseCode.value)}`);
    const result = await response.json();
    if (result.success && result.data) {
      teacherData.value = result.data;
      
      // 如果老師端關閉了搶答（或重置），則解鎖學生的點擊狀態
      if (!result.data.isBuzzerActive) {
        hasResponded.value = false;
      }
      return true;
    }
    return false;
  } catch (e) {
    console.error("更新狀態失敗", e);
    return false;
  }
}

async function connectToTeacher() {
  if (!courseCode.value) return alert("請輸入代碼");
  
  // 1. 如果已有定時器，先清除，避免重複連線
  if (pollingTimer) clearInterval(pollingTimer);
  
  isConnecting.value = true;
  const success = await updateStatus();
  isConnecting.value = false;

  if (success) {
    // 2. 連線成功後才開啟每 3 秒的同步
    pollingTimer = setInterval(updateStatus, 3000);
  } else {
    alert("找不到這個代碼，請確認老師是否已建立課程");
  }
}

// 停止輪詢並清空資料
function disconnect() {
  if (pollingTimer) {
    clearInterval(pollingTimer);
    pollingTimer = null;
  }
  teacherData.value = null;
  hasResponded.value = false;
}

async function sendResponse(type, value) {
  // type: 'buzzer' (搶答) 或 'poll' (投票)
  // value: 'clicked' 或 '選項名稱'
  if (hasResponded.value) return; // 已回應則不執行

  hasResponded.value = true; // 立即鎖定 UI

  await fetch(GAS_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'text/plain' }, // 使用 text/plain 以避開 GAS 的 CORS 預檢問題
    body: JSON.stringify({
      action: 'submitResponse',
      teacherEmail: courseCode.value, // 老師的代碼
      studentName: studentName.value,  // 使用綁定的姓名
      type: type,
      response: value,
      timestamp: Date.now()
    })
  });
  alert("已傳送回應！");
}

// 3. 重要：當組件卸載時，務必清除定時器防止記憶體洩漏
onUnmounted(disconnect);
</script>

<template>
  <section id="center">
    <div class="hero">
      <img :src="heroImg" class="base" width="170" height="179" alt="" />
      <img :src="vueLogo" class="framework" alt="Vue logo" />
      <img :src="viteLogo" class="vite" alt="Vite logo" />
    </div>
    <div class="connection-panel">
      <input 
        v-model="studentName" 
        placeholder="請輸入您的姓名" 
        :disabled="isConnecting || !!pollingTimer"
      />
      <input 
        v-model="courseCode" 
        placeholder="輸入老師的 Email 代碼" 
        :disabled="isConnecting || !!pollingTimer"
      />
      <button v-if="!pollingTimer" @click="connectToTeacher" :disabled="isConnecting">
        {{ isConnecting ? '連線中...' : '進入教室' }}
      </button>
      <button v-else @click="disconnect" class="leave-btn">離開教室</button>
    </div>
    <div v-if="teacherData" class="status-info">
      <p>目前狀態：{{ teacherData.status || '等待中' }}</p>
      <!-- 互動功能範例：假設資料中有 isBuzzerActive 標記 -->
      <div v-if="teacherData.isBuzzerActive" class="interaction">
        <button 
          @click="sendResponse('buzzer', 'clicked')" 
          class="buzzer-btn"
          :disabled="hasResponded"
        >
          {{ hasResponded ? '已傳送，等待結果...' : '立即搶答！' }}
        </button>
      </div>
    </div>
    <div>
      <h1>Get started</h1>
      <p>Edit <code>src/App.vue</code> and save to test <code>HMR</code></p>
    </div>
    <button type="button" class="counter" @click="count++">
      Count is {{ count }}
    </button>
  </section>

  <div class="ticks"></div>

  <section id="next-steps">
    <div id="docs">
      <svg class="icon" role="presentation" aria-hidden="true">
        <use href="/icons.svg#documentation-icon"></use>
      </svg>
      <h2>Documentation</h2>
      <p>Your questions, answered</p>
      <ul>
        <li>
          <a href="https://vite.dev/" target="_blank">
            <img class="logo" :src="viteLogo" alt="" />
            Explore Vite
          </a>
        </li>
        <li>
          <a href="https://vuejs.org/" target="_blank">
            <img class="button-icon" :src="vueLogo" alt="" />
            Learn more
          </a>
        </li>
      </ul>
    </div>
    <div id="social">
      <svg class="icon" role="presentation" aria-hidden="true">
        <use href="/icons.svg#social-icon"></use>
      </svg>
      <h2>Connect with us</h2>
      <p>Join the Vite community</p>
      <ul>
        <li>
          <a href="https://github.com/vitejs/vite" target="_blank">
            <svg class="button-icon" role="presentation" aria-hidden="true">
              <use href="/icons.svg#github-icon"></use>
            </svg>
            GitHub
          </a>
        </li>
        <li>
          <a href="https://chat.vite.dev/" target="_blank">
            <svg class="button-icon" role="presentation" aria-hidden="true">
              <use href="/icons.svg#discord-icon"></use>
            </svg>
            Discord
          </a>
        </li>
        <li>
          <a href="https://x.com/vite_js" target="_blank">
            <svg class="button-icon" role="presentation" aria-hidden="true">
              <use href="/icons.svg#x-icon"></use>
            </svg>
            X.com
          </a>
        </li>
        <li>
          <a href="https://bsky.app/profile/vite.dev" target="_blank">
            <svg class="button-icon" role="presentation" aria-hidden="true">
              <use href="/icons.svg#bluesky-icon"></use>
            </svg>
            Bluesky
          </a>
        </li>
      </ul>
    </div>
  </section>

  <div class="ticks"></div>
  <section id="spacer"></section>
</template>
