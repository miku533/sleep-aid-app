<template>
  <div class="audio-player">
    <audio ref="audio" :src="currentTrack.src" @ended="playNext"></audio>
    <div class="track-info">
      <p>正在播放: {{ currentTrack.name }}</p>
    </div>
    <div class="controls">
      <button @click="playPrev" class="control-button">«</button>
      <button @click="togglePlay" class="play-button">
        {{ isPlaying ? '❚❚' : '►' }}
      </button>
      <button @click="playNext" class="control-button">»</button>
    </div>
    <div class="volume-control">
      <input type="range" min="0" max="1" step="0.01" v-model="volume" @input="setVolume">
    </div>
  </div>
</template>

<script>
export default {
  name: 'AudioPlayer',
  data() {
    return {
      isPlaying: false,
      currentTrackIndex: 0,
      playlist: [
        { name: '雨声', src: 'https://www.soundjay.com/nature/sounds/rain-01.mp3' },
        { name: '篝火', src: 'https://www.soundjay.com/nature/sounds/campfire-1.mp3' },
        { name: '森林', src: 'https://www.soundjay.com/nature/sounds/forest-1.mp3' },
      ],
      timer: null,
      volume: 0.5,
    };
  },
  computed: {
    currentTrack() {
      return this.playlist[this.currentTrackIndex];
    },
  },
  methods: {
    togglePlay() {
      this.isPlaying = !this.isPlaying;
      if (this.isPlaying) {
        this.fadeIn();
        this.startTimer();
      } else {
        this.fadeOut();
        this.stopTimer();
      }
    },
    playNext() {
      this.currentTrackIndex = (this.currentTrackIndex + 1) % this.playlist.length;
      this.playCurrentTrack();
    },
    playPrev() {
      this.currentTrackIndex = (this.currentTrackIndex - 1 + this.playlist.length) % this.playlist.length;
      this.playCurrentTrack();
    },
    playCurrentTrack() {
      this.$nextTick(() => {
        if (this.isPlaying) {
          this.$refs.audio.play();
        }
      });
    },
    startTimer() {
      this.stopTimer(); // Clear any existing timer
      this.timer = setInterval(() => {
        this.playNext();
      }, 600000); // 10 minutes
    },
    stopTimer() {
      if (this.timer) {
        clearInterval(this.timer);
        this.timer = null;
      }
    },
    setVolume() {
      this.$refs.audio.volume = this.volume;
    },
    fadeIn() {
      const audio = this.$refs.audio;
      audio.volume = 0;
      audio.play();
      let vol = 0;
      const interval = setInterval(() => {
        if (vol < this.volume) {
          vol += 0.1;
          audio.volume = Math.min(vol, this.volume);
        } else {
          clearInterval(interval);
        }
      }, 100);
    },
    fadeOut() {
      const audio = this.$refs.audio;
      let vol = audio.volume;
      const interval = setInterval(() => {
        if (vol > 0) {
          vol -= 0.1;
          audio.volume = Math.max(vol, 0);
        } else {
          clearInterval(interval);
          audio.pause();
        }
      }, 100);
    },
  },
  beforeUnmount() {
    this.stopTimer();
  },
};
</script>

<style scoped>
.audio-player {
  position: absolute;
  bottom: 20px;
  right: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 15px;
  background-color: rgba(0, 0, 0, 0.5);
  border-radius: 10px;
  padding: 15px;
}

.track-info p {
  margin: 0;
  font-size: 16px;
  color: var(--text-color);
}

.controls {
  display: flex;
  align-items: center;
  gap: 20px;
}

.play-button {
  background-color: transparent;
  border: 2px solid var(--text-color);
  color: var(--text-color);
  width: 60px;
  height: 60px;
  border-radius: 50%;
  font-size: 24px;
  cursor: pointer;
  transition: all 0.2s ease-in-out;
}

.play-button:hover {
  background-color: rgba(255, 255, 255, 0.1);
  transform: scale(1.1);
}

.control-button {
  background-color: transparent;
  border: none;
  color: var(--text-color);
  font-size: 24px;
  cursor: pointer;
}
</style>