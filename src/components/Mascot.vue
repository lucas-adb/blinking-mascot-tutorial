<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';

const mascotId = 'mascot';
const pupilOffsetMax = 7;

const blinkRef = ref<ReturnType<typeof setTimeout> | null>(null);
const blinkOffRef = ref<ReturnType<typeof setTimeout> | null>(null);
const isBlinking = ref(false);
const eyeOffset = ref({ x: 0, y: 0 });

const leftEyeCenter = { x: 68.5052, y: 60.173 };
const rightEyeCenter = { x: 138.68, y: 60.173 };

let handleMouse: (e: MouseEvent) => void;
let handleTouch: (e: TouchEvent) => void;

const handleMove = (clientX: number, clientY: number) => {
  const svgElement = document.getElementById(mascotId);
  if (!svgElement) return;

  const rect = svgElement.getBoundingClientRect();
  const svgCenterX = rect.left + rect.width / 2;
  const svgCenterY = rect.top + rect.height / 2;

  const offsetX = clientX - svgCenterX;
  const offsetY = clientY - svgCenterY;
  const maxOffset = pupilOffsetMax;

  const distance = Math.sqrt(offsetX * offsetX + offsetY * offsetY);
  const clampedDistance = Math.min(distance, maxOffset);

  const angle = Math.atan2(offsetY, offsetX);

  const moveX = clampedDistance * Math.cos(angle);
  const moveY = clampedDistance * Math.sin(angle);
  eyeOffset.value = { x: moveX, y: moveY };
};

const scheduleBlink = () => {
  const nextBlinkInterval = Math.random() * 3000 + 2000;
  blinkRef.value = setTimeout(() => {
    isBlinking.value = true;
    blinkOffRef.value = setTimeout(() => (isBlinking.value = false), 180);
    scheduleBlink();
  }, nextBlinkInterval);
};

onMounted(() => {
  handleMouse = (e: MouseEvent) => handleMove(e.clientX, e.clientY);
  handleTouch = (e: TouchEvent) => {
    if (e.touches.length > 0) {
      const t = e.touches[0];
      if (!t) return;
      handleMove(t.clientX, t.clientY);
    }
  };

  window.addEventListener('mousemove', handleMouse);
  window.addEventListener('touchmove', handleTouch);
  scheduleBlink();
});

onUnmounted(() => {
  window.removeEventListener('mousemove', handleMouse);
  window.removeEventListener('touchmove', handleTouch);
  if (blinkRef.value) clearTimeout(blinkRef.value);
  if (blinkOffRef.value) clearTimeout(blinkOffRef.value);
});
</script>

<template>
  <svg
    id="mascot"
    width="208"
    height="176"
    viewBox="0 0 208 176"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
  >
    <path
      id="face"
      d="M62.6562 0C82.3468 -1.55696e-05 89.495 4.84557 94.5898 8.29883C97.4106 10.2108 99.6025 11.6953 102.944 11.6953C106.399 11.6952 108.643 10.2111 111.478 8.33594C116.338 5.12054 122.937 0.755859 140.35 0.755859C167.918 0.755993 195.574 19.8758 195.574 51.7959C195.574 67.515 195.574 76.1322 197.157 82.0391C197.62 83.7668 198.67 86.0275 199.924 88.7275C202.956 95.2587 207.182 104.36 207.183 114.702C207.183 162.313 138.269 175.349 102.158 175.437C66.5395 175.522 0 160.961 0 114.702C0.000287519 104.788 4.41409 95.5251 7.88281 88.2451C9.52847 84.7913 10.9611 81.7835 11.6094 79.3643C12.9061 74.525 12.5337 70.6177 12.1035 66.1064C11.8654 63.6088 11.6094 60.9256 11.6094 57.7969C11.6094 25.8767 30.5978 0.000106866 62.6562 0Z"
      fill="#000002"
    />
    <path
      id="left-sclera"
      fillRule="evenodd"
      clipRule="evenodd"
      d="M68.5039 23.3916C50.0485 23.3916 35.087 39.8485 35.0869 60.1494C35.0869 80.4504 50.0485 96.9082 68.5039 96.9082C86.9593 96.9082 101.92 80.4504 101.92 60.1494C101.92 39.8486 86.9592 23.3917 68.5039 23.3916Z"
      fill="#fff"
    />
    <path
      id="right-sclera"
      fillRule="evenodd"
      clipRule="evenodd"
      d="M138.679 23.3916C120.223 23.3916 105.262 39.8485 105.262 60.1494C105.262 80.4504 120.223 96.9082 138.679 96.9082C157.134 96.9081 172.095 80.4503 172.095 60.1494C172.095 39.8486 157.134 23.3917 138.679 23.3916Z"
      fill="#fff"
    />
    <path
      id="mouth"
      fillRule="evenodd"
      clipRule="evenodd"
      d="M99.9521 114.845L99.9346 114.843C99.4186 114.776 98.8451 114.696 98.2305 114.609C95.4513 114.218 91.8226 113.706 88.7852 113.846C86.864 113.934 84.4163 114.287 82.2051 115.593C79.6998 117.072 77.9856 119.491 77.46 122.572C77.0777 124.813 77.3134 127.094 78.3555 129.189C79.3706 131.23 80.9334 132.658 82.4902 133.639C85.4368 135.494 89.1184 136.221 92.1758 136.545C98.4873 137.214 105.477 136.467 108.084 136.127C110.723 135.783 117.593 134.652 123.421 132.323C126.241 131.196 129.573 129.502 131.876 126.89C133.097 125.504 134.182 123.686 134.562 121.436C134.927 119.279 134.566 117.176 133.703 115.256L133.523 114.874L133.262 114.37C131.896 111.911 129.746 110.278 127.171 109.588C124.736 108.936 122.34 109.235 120.511 109.65C117.637 110.303 114.383 111.717 111.906 112.793C111.354 113.033 110.839 113.256 110.377 113.45C109.056 114.005 107.958 114.465 106.999 114.817C105.985 115.19 105.493 115.302 105.351 115.32C105.196 115.34 104.677 115.361 103.588 115.269C102.564 115.182 101.375 115.028 99.9521 114.845Z"
      fill="#fff"
    />
    <path
      id="left-iris"
      fillRule="evenodd"
      clipRule="evenodd"
      d="M78.0356 46.4944C76.6077 42.8162 73.7049 38.4295 68.5052 38.4288C63.3051 38.4291 60.4002 42.8159 58.9722 46.4944C57.4388 50.4448 56.782 55.4246 56.8089 60.173C56.8359 64.9249 57.5496 69.8886 59.0897 73.8176C60.4993 77.4136 63.3641 81.8699 68.5052 81.8702C73.646 81.8695 76.5086 77.4133 77.9181 73.8176C79.458 69.8888 80.1719 64.9252 80.1989 60.173C80.2258 55.4243 79.5689 50.4446 78.0356 46.4944Z"
      fill="#000002"
      :transform="`translate(${eyeOffset.x} ${eyeOffset.y}) translate(${leftEyeCenter.x} ${leftEyeCenter.y}) scale(1, ${isBlinking ? 0 : 1}) translate(-${leftEyeCenter.x} -${leftEyeCenter.y})`"
      class="iris"
    />
    <path
      id="right-iris"
      fillRule="evenodd"
      clipRule="evenodd"
      d="M148.21 46.4944C146.782 42.8162 143.88 38.4295 138.68 38.4288C133.48 38.4291 130.575 42.8159 129.147 46.4944C127.613 50.4448 126.957 55.4246 126.984 60.173C127.011 64.9249 127.724 69.8886 129.264 73.8176C130.674 77.4136 133.539 81.8699 138.68 81.8702C143.821 81.8695 146.683 77.4133 148.093 73.8176C149.633 69.8888 150.347 64.9252 150.374 60.173C150.4 55.4243 149.744 50.4446 148.21 46.4944Z"
      fill="#000002"
      :transform="`translate(${eyeOffset.x} ${eyeOffset.y}) translate(${rightEyeCenter.x} ${rightEyeCenter.y}) scale(1, ${isBlinking ? 0 : 1}) translate(-${rightEyeCenter.x} -${rightEyeCenter.y})`"
      class="iris"
    />
  </svg>
</template>

<style scoped>
.iris {
  transition: transform 140ms ease;
}
</style>
