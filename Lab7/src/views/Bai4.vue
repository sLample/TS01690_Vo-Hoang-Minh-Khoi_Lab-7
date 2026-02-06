<template>
  <div class="bai4-wrapper">
    <Login v-if="!user" @login="user = $event" />
    <Comment v-else :user="user" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Login from '../components/Login.vue';
import Comment from '../components/Comment.vue';

const user = ref('')
</script>
