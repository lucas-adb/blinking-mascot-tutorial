<script setup lang="ts">
import Form from './components/Form.vue';
import Mascot from './components/Mascot.vue';
</script>

<template>
  <div class="wrapper">
    <main class="main">
      <div class="mascot-wrapper">
        <Mascot />
      </div>
      <Form />
    </main>
  </div>
</template>

<style scoped>
.wrapper {
  display: flex;
  height: 100vh;
  background-color: #f3c93f;
}

.main {
  width: 100%;
  max-width: 24rem;
  margin: auto;
  background-color: #f9fafb;
  border-radius: 1rem;
  padding: 2rem 2rem 4rem 2rem;
  box-shadow:
    rgba(0, 0, 0, 0.1) 0px 1px 3px 0px,
    rgba(0, 0, 0, 0.06) 0px 1px 2px 0px;
}

.mascot-wrapper {
  width: 10rem;
  display: flex;
  justify-content: center;
  margin-inline: auto;
}
</style>
