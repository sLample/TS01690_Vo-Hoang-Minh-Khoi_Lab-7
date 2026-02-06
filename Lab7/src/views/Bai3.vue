<template>
  <div class="bai3">
    <div class="bai3-grid">
      <!-- FORM -->
      <div>
        <h3>Form Đăng Ký</h3>

        <label>Họ tên:</label>
        <input v-model="user.name" />

        <label>Email:</label>
        <input v-model="user.email" />

        <label>Mật khẩu:</label>
        <input type="password" v-model="user.password" />

        <label>Ngày sinh:</label>
        <input type="date" v-model="user.birthday" />

        <label>Giới tính:</label>
        <div class="inline">
          <label><input type="radio" value="Nam" v-model="user.gender" /> Nam</label>
          <label><input type="radio" value="Nữ" v-model="user.gender" /> Nữ</label>
          <label><input type="radio" value="Khác" v-model="user.gender" /> Khác</label>
        </div>

        <label>Ngôn ngữ:</label>
        <div class="inline">
          <label>
            <input type="checkbox" value="Tiếng Việt" v-model="user.languages" />
            Tiếng Việt
          </label>
          <label>
            <input type="checkbox" value="Tiếng Anh" v-model="user.languages" />
            Tiếng Anh
          </label>
          <label>
            <input type="checkbox" value="Tiếng Nhật" v-model="user.languages" />
            Tiếng Nhật
          </label>
        </div>

        <button @click="submit">Đăng ký</button>
      </div>

      <!-- INFO -->
      <div v-if="submitted">
        <h3>Thông tin đã đăng ký:</h3>

        <p><strong>Họ tên:</strong> {{ user.name }}</p>
        <p><strong>Email:</strong> {{ user.email }}</p>
        <p><strong>Ngày sinh:</strong> {{ formatDate(user.birthday) }}</p>
        <p><strong>Giới tính:</strong> {{ user.gender }}</p>
        <p><strong>Ngôn ngữ:</strong> {{ user.languages.join(', ') }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const user = ref({
  name: '',
  email: '',
  password: '',
  birthday: '',
  gender: '',
  languages: []
})

const submitted = ref(false)

const submit = () => {
  submitted.value = true
}

const formatDate = (date) => {
  if (!date) return ''
  const d = new Date(date)
  return d.toLocaleDateString('vi-VN')
}
</script>
