<script setup lang="ts">
import UserForm from './components/UserForm.vue'
import type { IUserFormForm } from './components/types'

const handleSubmit = (data: IUserFormForm) => {
  console.log('表单提交数据:', data)
}

const handleReset = () => {
  console.log('表单已重置')
}
</script>

<template>
  <div style="max-width: 800px; margin: 40px auto; padding: 0 20px;">
    <h2>用户表单</h2>
    <UserForm @submit="handleSubmit" @reset="handleReset" />
  </div>
</template>
