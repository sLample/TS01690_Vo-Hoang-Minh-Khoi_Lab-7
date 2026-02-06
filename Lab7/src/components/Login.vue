<template>
  <div class="login-box">
    <h3>Đăng Nhập</h3>

    <label>Tên đăng nhập:</label>
    <input v-model="username" placeholder="Nhập tên" />

    <label>Mật khẩu:</label>
    <input type="password" placeholder="•••" />

    <button @click="login">Đăng nhập</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const emit = defineEmits(['login'])

const username = ref('')

const login = () => {
  if (username.value) {
    emit('login', username.value)
  }
}
</script>
