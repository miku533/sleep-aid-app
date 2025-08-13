<template>
  <div class="sleep-tracker">
    <div class="tracker-header" @click="toggleCollapse">
      <h3>睡眠记录 (´-ω-`)</h3>
      <span>{{ isCollapsed ? '点击展开' : '点击折叠' }}</span>
    </div>

    <div v-if="!isCollapsed" class="tracker-content">
      <button @click="startTimer" :disabled="isTracking">开始记录</button>
      <button @click="stopTimer" :disabled="!isTracking">结束记录</button>
      
      <div v-if="startTime" class="time-display">
        <p>开始时间: {{ formattedStartTime }}</p>
        <p v-if="endTime">结束时间: {{ formattedEndTime }}</p>
        <p v-if="endTime">总时长: {{ duration.text }} ( ´ ▽ ` )ﾉ</p>
      </div>
    </div>

    <div v-if="showSleepyCatModal" class="sleepy-cat-modal">
      <div class="modal-content">
        <p>{{ sleepyCatMessage }}</p>
        <div v-if="!finalMessage">
          <button @click="handleYes">是</button>
          <button @click="handleNo">否</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SleepTracker',
  data() {
    return {
      isCollapsed: true,
      isTracking: false,
      startTime: null,
      endTime: null,
      showSleepyCatModal: false,
      sleepyCatMessage: '',
      finalMessage: false,
    };
  },
  computed: {
    formattedStartTime() {
      if (!this.startTime) return '';
      return new Date(this.startTime).toLocaleString('zh-CN');
    },
    formattedEndTime() {
      if (!this.endTime) return '';
      return new Date(this.endTime).toLocaleString('zh-CN');
    },
    duration() {
      if (!this.startTime || !this.endTime) return { raw: 0, text: '' };
      const diff = this.endTime - this.startTime;
      const hours = Math.floor(diff / 3600000);
      const minutes = Math.floor((diff % 3600000) / 60000);
      const seconds = Math.floor((diff % 60000) / 1000);
      return {
        raw: diff,
        text: `${hours}小时 ${minutes}分钟 ${seconds}秒`
      };
    },
  },
  methods: {
    toggleCollapse() {
      if (this.checkAndTriggerSleepyCatEvent()) {
        return;
      }
      this.isCollapsed = !this.isCollapsed;
    },
    checkAndTriggerSleepyCatEvent() {
      if (this.duration.raw >= 3600000 && !this.isTracking) { // 1 hour
        this.triggerSleepyCatEvent();
        return true;
      }
      return false;
    },
    startTimer() {
      this.isTracking = true;
      this.startTime = new Date();
      this.endTime = null;
    },
    stopTimer() {
      this.isTracking = false;
      this.endTime = new Date();
    },
    triggerSleepyCatEvent() {
      this.sleepyCatMessage = '主人睡着了喵？(๑• . •๑)';
      this.finalMessage = false;
      this.showSleepyCatModal = true;
    },
    handleYes() {
      this.sleepyCatMessage = '愿主人做个好梦喵 ( ´ ω ` )ノﾞ';
      this.finalMessage = true;
      setTimeout(() => {
        window.close();
      }, 3000);
    },
    handleNo() {
      this.sleepyCatMessage = '我会陪着主人直到主人睡着的喵 (´｡• ᵕ •｡`)';
      this.finalMessage = true;
      setTimeout(() => {
        this.showSleepyCatModal = false;
      }, 3000);
    },
  },
};
</script>

<style scoped>
.sleep-tracker {
  position: absolute;
  bottom: 20px;
  left: 20px;
  background-color: rgba(0, 0, 0, 0.5);
  border-radius: 10px;
  padding: 15px;
  color: var(--text-color);
  max-width: 350px;
  z-index: 10;
  cursor: pointer;
}

.tracker-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.tracker-header h3 {
  margin: 0;
}

.tracker-content {
  margin-top: 15px;
  border-top: 1px solid var(--text-color);
  padding-top: 15px;
}

.time-display {
  margin-top: 15px;
}

button {
  margin-right: 10px;
  background-color: transparent;
  border: 1px solid var(--text-color);
  color: var(--text-color);
  padding: 5px 10px;
  border-radius: 5px;
  cursor: pointer;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.sleepy-cat-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 100;
}

.modal-content {
  background-color: var(--background-color);
  padding: 30px;
  border-radius: 15px;
  text-align: center;
  border: 1px solid var(--text-color);
}
</style>