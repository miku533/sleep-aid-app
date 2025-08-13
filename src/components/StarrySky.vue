<template>
  <div class="starry-sky">
    <div class="moon" @click="$emit('moon-clicked')"></div>
    <div class="stars"></div>
    <div class="shooting-star"></div>
    <div class="shooting-star"></div>
  </div>
</template>

<script>
export default {
  name: 'StarrySky',
  emits: ['moon-clicked'],
};
</script>

<style lang="scss" scoped>
@use "sass:math";
@use "sass:list";

.starry-sky {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: var(--background-color);
}

.moon {
  position: absolute;
  top: 50px;
  left: 50px;
  width: 80px; /* a bit smaller */
  height: 80px;
  background-color: var(--moon-color);
  border-radius: 50%;
  box-shadow: 0 0 25px var(--moon-color);
  cursor: pointer;
  z-index: 1;
}

/* Helper function to generate random values */
@function random_range($min, $max) {
  $rand: math.random();
  $random_range: $min + floor($rand * (($max - $min) + 1));
  @return $random_range;
}

.stars {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

/* Generate stars using box-shadow */
@function stars($count) {
  $shadows: ();
  @for $i from 1 through $count {
    $shadows: list.append($shadows, (math.random(2000) + px) (math.random(2000) + px) var(--star-color-1), comma);
    $shadows: list.append($shadows, (math.random(2000) + px) (math.random(2000) + px) var(--star-color-2), comma);
  }
  @return $shadows;
}

.stars:after {
  content: " ";
  position: absolute;
  top: 0;
  left: 0;
  width: 1px;
  height: 1px;
  background: transparent;
  box-shadow: stars(700);
  animation: animStar 200s linear infinite;
}

@keyframes animStar {
  from {
    transform: translateY(0px);
  }
  to {
    transform: translateY(-2000px);
  }
}

.shooting-star {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 2px;
  height: 2px;
  background: #fff;
  border-radius: 50%;
  box-shadow: 0 0 6px #fff;
  animation: shooting 3s linear infinite;
}

.shooting-star:nth-child(2) {
  top: 20%;
  left: 80%;
  animation-delay: 1s;
  animation-duration: 2.5s;
}

@keyframes shooting {
  0% {
    transform: translate(0, 0);
    opacity: 1;
  }
  100% {
    transform: translate(-300px, 300px);
    opacity: 0;
  }
}
</style>
