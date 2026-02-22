<script setup lang="ts">
import JSConfetti from 'js-confetti';

const jsConfetti = new JSConfetti();

const submit = () => {
  jsConfetti.addConfetti();
};
</script>

<template>
  <form @submit.prevent="submit" class="form">
    <div>
      <label for="email" class="label">EMAIL</label>
      <input type="email" class="text-input" name="email" id="email" required />
    </div>
    <div>
      <label for="password" class="label">PASSWORD</label>
      <input
        type="password"
        class="text-input"
        name="password"
        id="password"
        required
      />
    </div>
    <button type="submit" class="submit">SUBMIT</button>
  </form>
</template>

<style scoped>
.form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.label {
  display: block;
  margin-bottom: 0.5rem;
  font-family: 'Londrina Solid', sans-serif;
}

.text-input {
  margin: auto;
  padding: 0.5rem;
  border: 1px solid #d1d5dc;
  border-radius: 0.5rem;
  width: 100%;
}

.submit {
  width: 100%;
  padding: 0.5rem 1rem;
  color: #fff;
  background-color: #f3c93fff;
  border-radius: 0.5rem;
  border: none;
  cursor: pointer;
  font-family: 'Londrina Solid', sans-serif;
  font-size: 2rem;
}

.submit:hover {
  background-color: #f3c93fe6;
}
</style>
