<template>
  <div class="breathing-guide">
    <div class="circle" :class="{ animate: isAnimating }" :style="animationStyle"></div>
    <p class="instruction">{{ instruction }}</p>
    <button @click="toggleAnimation" class="control-button">
      {{ isAnimating ? '停止' : '开始呼吸' }}
    </button>
    <div class="mode-selector">
      <button @click="setMode('4-7-8')" :class="{ active: currentMode.name === '4-7-8' }">4-7-8</button>
      <button @click="setMode('Box')" :class="{ active: currentMode.name === 'Box' }">盒式</button>
      <button @click="setMode('Relax')" :class="{ active: currentMode.name === 'Relax' }">放松</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'BreathingGuide',
  data() {
    return {
      isAnimating: false,
      instruction: '点击开始，跟随光圈进行呼吸',
      instructions: {
        inhale: '吸气...',
        hold: '保持...',
        exhale: '呼气...',
      },
      timeouts: [],
      modes: {
        '4-7-8': { name: '4-7-8', timings: [4000, 7000, 8000], total: 19000 },
        'Box': { name: 'Box', timings: [4000, 4000, 4000, 4000], total: 16000 },
        'Relax': { name: 'Relax', timings: [4000, 11000], total: 15000 }
      },
      currentMode: null
    };
  },
  computed: {
    animationStyle() {
      if (!this.isAnimating) return {};
      const { total } = this.currentMode;
      return {
        animationDuration: `${total / 1000}s`,
      };
    }
  },
  created() {
    this.currentMode = this.modes['4-7-8'];
  },
  methods: {
    setMode(modeName) {
      this.currentMode = this.modes[modeName];
      if (this.isAnimating) {
        this.stopBreathingCycle();
        this.startBreathingCycle();
      }
    },
    toggleAnimation() {
      this.isAnimating = !this.isAnimating;
      if (this.isAnimating) {
        this.startBreathingCycle();
      } else {
        this.stopBreathingCycle();
      }
    },
    startBreathingCycle() {
      this.stopBreathingCycle(); // Clear previous timeouts
      this.isAnimating = true;

      const { name, timings, total } = this.currentMode;

      if (name === '4-7-8') {
        this.instruction = this.instructions.inhale;
        // After 4s, change to 'hold'
        this.timeouts.push(setTimeout(() => { this.instruction = this.instructions.hold; }, timings[0]));
        // After 4s + 7s, change to 'exhale'
        this.timeouts.push(setTimeout(() => { this.instruction = this.instructions.exhale; }, timings[0] + timings[1]));
      } else if (name === 'Box') {
        this.instruction = this.instructions.inhale;
        // After 4s, change to 'hold'
        this.timeouts.push(setTimeout(() => { this.instruction = this.instructions.hold; }, timings[0]));
        // After 4s + 4s, change to 'exhale'
        this.timeouts.push(setTimeout(() => { this.instruction = this.instructions.exhale; }, timings[0] + timings[1]));
        // After 4s + 4s + 4s, change to 'hold'
        this.timeouts.push(setTimeout(() => { this.instruction = this.instructions.hold; }, timings[0] + timings[1] + timings[2]));
      } else if (name === 'Relax') {
        this.instruction = this.instructions.inhale;
        // After 4s, change to 'exhale'
        this.timeouts.push(setTimeout(() => { this.instruction = this.instructions.exhale; }, timings[0]));
      }

      this.timeouts.push(setTimeout(this.startBreathingCycle, total));
    },
    stopBreathingCycle() {
      this.timeouts.forEach(clearTimeout);
      this.timeouts = [];
      this.isAnimating = false;
      this.instruction = '点击开始，跟随光圈进行呼吸';
    },
  },
  beforeUnmount() {
    this.stopBreathingCycle();
  },
};
</script>

<style scoped>
.breathing-guide {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.circle {
  width: 100px;
  height: 100px;
  background-color: var(--moon-color);
  border-radius: 50%;
  transition: transform 4s ease-in-out;
}

.circle.animate {
  animation-name: breathe;
  animation-timing-function: ease-in-out;
  animation-iteration-count: infinite;
}

@keyframes breathe {
  0%, 100% {
    transform: scale(0.5);
    box-shadow: 0 0 0 0 rgba(241, 233, 210, 0.4);
  }
  50% {
    transform: scale(1);
    box-shadow: 0 0 20px 10px rgba(241, 233, 210, 0);
  }
}

.instruction {
  margin-top: 20px;
  font-size: 18px;
  color: var(--text-color);
}

.control-button {
  margin-top: 20px;
  background-color: transparent;
  border: 1px solid var(--text-color);
  color: var(--text-color);
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
}

.mode-selector {
  margin-top: 20px;
}

.mode-selector button {
  background-color: transparent;
  border: 1px solid var(--text-color);
  color: var(--text-color);
  padding: 5px 10px;
  margin: 0 5px;
  border-radius: 5px;
  cursor: pointer;
}

.mode-selector button.active {
  background-color: var(--text-color);
  color: var(--background-color);
}
</style>
