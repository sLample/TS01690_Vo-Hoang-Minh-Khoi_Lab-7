<template>
  <div class="comment-box">
    <h3>Bình luận bài viết</h3>

    <img
      src="https://images.unsplash.com/photo-1542838132-92c53300491e"
      class="post-img"
    />

    <h4>8 loại rau củ quả giàu canxi</h4>
    <p class="desc">
      Canxi là khoáng chất cần thiết đối với cơ thể người. Có nhiều cách để
      bổ sung canxi, trong đó bổ sung qua đường ăn uống là cách tốt nhất...
    </p>

    <textarea v-model="comment" placeholder="Nhập bình luận của bạn"></textarea>
    <button class="btn-green" @click="send">Gửi bình luận</button>

    <h4>Danh sách các bình luận:</h4>
    <ul>
      <li v-for="(c, i) in comments" :key="i">
        <strong>{{ user }}:</strong> {{ c }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref } from 'vue'
defineProps({ user: String })

const comment = ref('')
const comments = ref([])

const send = () => {
  if (comment.value) {
    comments.value.push(comment.value)
    comment.value = ''
  }
}
</script>
