<script setup lang="ts">
import { reactive, ref } from 'vue'
import {
  ElForm,
  ElFormItem,
  ElInput,
  ElInputNumber,
  ElRadioGroup,
  ElRadio,
  ElSelect,
  ElOption,
  ElSwitch,
  ElRow,
  ElCol,
  ElButton,
} from 'element-plus'
import type { FormInstance, FormRules } from 'element-plus'

import type { IUserFormForm } from './types'

const formRef = ref<FormInstance>()

const formData = reactive<IUserFormForm>({
  name: '',
  age: 0,
  gender: '',
  role: '',
  enabled: true,
  remark: '',
})

const formRules = reactive<FormRules<IUserFormForm>>({
  name: [{ required: true, message: '请输入姓名', trigger: 'blur' }],
  age: [{ required: true, message: '请输入年龄', trigger: 'blur' }],
  role: [{ required: true, message: '请选择角色', trigger: 'change' }],
})

const emit = defineEmits<{
  submit: [data: IUserFormForm]
  reset: []
}>()

const validate = async (): Promise<boolean> => {
  if (!formRef.value) return false
  return formRef.value.validate().then(() => true).catch(() => false)
}

const resetFields = () => {
  formRef.value?.resetFields()
  emit('reset')
}

const getFormData = (): IUserFormForm => {
  return { ...formData }
}

const setFormData = (data: Partial<IUserFormForm>) => {
  Object.assign(formData, data)
}

const handleSubmit = async () => {
  const valid = await validate()
  if (valid) {
    emit('submit', getFormData())
  }
}

defineExpose({
  validate,
  resetFields,
  getFormData,
  setFormData,
})
</script>

<template>
  <el-form ref="formRef" :model="formData" :rules="formRules" label-width="auto">
    <el-row :gutter="20">
      <!-- 姓名 -->
      <el-col :span="12">
        <el-form-item label="姓名" prop="name">
          <el-input v-model="formData.name" placeholder="请输入姓名" />
        </el-form-item>
      </el-col>

      <!-- 年龄 -->
      <el-col :span="12">
        <el-form-item label="年龄" prop="age">
          <el-input-number v-model="formData.age" :min="0" :max="150" style="width: 100%" />
        </el-form-item>
      </el-col>

      <!-- 性别 -->
      <el-col :span="24">
        <el-form-item label="性别" prop="gender">
          <el-radio-group v-model="formData.gender">
            <el-radio value="male">男</el-radio>
            <el-radio value="female">女</el-radio>
          </el-radio-group>
        </el-form-item>
      </el-col>

      <!-- 角色 -->
      <el-col :span="24">
        <el-form-item label="角色" prop="role">
          <el-select v-model="formData.role" placeholder="请选择角色" style="width: 100%">
            <el-option label="管理员" value="admin" />
            <el-option label="用户" value="user" />
          </el-select>
        </el-form-item>
      </el-col>

      <!-- 启用 -->
      <el-col :span="24">
        <el-form-item label="启用" prop="enabled">
          <el-switch v-model="formData.enabled" />
        </el-form-item>
      </el-col>

      <!-- 备注（仅角色为管理员时显示） -->
      <el-col :span="24" v-if="formData.role === 'admin'">
        <el-form-item label="备注" prop="remark">
          <el-input v-model="formData.remark" type="textarea" placeholder="请输入备注" />
        </el-form-item>
      </el-col>
    </el-row>

    <el-form-item>
      <el-button type="primary" @click="handleSubmit">提交</el-button>
      <el-button @click="resetFields">重置</el-button>
    </el-form-item>
  </el-form>
</template>
