<template>
  <StarrySky @moon-clicked="handleMoonClick" class="sky-background" />
  <BreathingGuide class="breathing-guide" />
  <AudioPlayer class="audio-player" />
  <SleepTracker class="sleep-tracker" />
</template>

<script>
import StarrySky from './components/StarrySky.vue';
import AudioPlayer from './components/AudioPlayer.vue';
import BreathingGuide from './components/BreathingGuide.vue';
import SleepTracker from './components/SleepTracker.vue';

export default {
  name: 'App',
  components: {
    StarrySky,
    AudioPlayer,
    BreathingGuide,
    SleepTracker,
  },
  data() {
    return {
      themes: ['midnight', 'dawn', 'ocean'],
      currentThemeIndex: 0,
    };
  },
  methods: {
    handleMoonClick() {
      this.currentThemeIndex = (this.currentThemeIndex + 1) % this.themes.length;
      document.documentElement.setAttribute('data-theme', this.themes[this.currentThemeIndex]);
    },
  },
};
</script>

<style scoped>
.sky-background {
  position: absolute;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.breathing-guide {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 10;
}

.audio-player {
  position: fixed;
  bottom: 20px;
  right: 20px;
  z-index: 20;
}

.sleep-tracker {
  position: fixed;
  bottom: 20px;
  left: 20px;
  z-index: 20;
}
</style>
