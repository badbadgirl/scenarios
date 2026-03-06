# Vue3 表单组件生成器

## 描述
根据字段配置 JSON 自动生成 Vue3 表单组件，使用 Composition API + TypeScript + Element Plus。

## 触发方式
当用户提供表单字段配置 JSON 并要求生成 Vue3 表单组件时激活此 skill。

## 字段配置 JSON 格式

用户提供的 JSON 配置应遵循以下结构：

```typescript
interface FormFieldConfig {
  /** 字段唯一标识，对应表单 model 的 key */
  field: string
  /** 表单项标签文本 */
  label: string
  /** 组件类型 */
  type: 'input' | 'textarea' | 'select' | 'radio' | 'checkbox' | 'switch' | 'date' | 'datetime' | 'number' | 'cascader' | 'upload'
  /** 默认值 */
  defaultValue?: any
  /** placeholder 提示文本 */
  placeholder?: string
  /** 是否必填，默认 false */
  required?: boolean
  /** 是否禁用，默认 false */
  disabled?: boolean
  /** 验证规则数组（Element Plus FormRules 格式） */
  rules?: Array<{
    required?: boolean
    message?: string
    trigger?: string | string[]
    min?: number
    max?: number
    pattern?: string
    validator?: string // 自定义校验函数名，需在组件中实现
  }>
  /** select / radio / checkbox 的选项列表 */
  options?: Array<{
    label: string
    value: string | number | boolean
    disabled?: boolean
  }>
  /** cascader 级联选择器的选项（嵌套结构） */
  cascaderOptions?: Array<{
    label: string
    value: string | number
    children?: Array<any>
  }>
  /** 栅格布局占据列数，默认 24（整行） */
  span?: number
  /** 组件额外属性，透传给 Element Plus 组件 */
  props?: Record<string, any>
  /** 是否显示该字段的条件表达式（引用其他字段值） */
  showWhen?: {
    field: string
    value: any
  }
}
```

## 生成规则

### 1. 文件结构
- 生成单文件组件（.vue），放置在 `src/components/` 目录下
- 文件名使用 PascalCase，如 `UserForm.vue`
- 使用 `<script setup lang="ts">` 语法

### 2. 模板结构
```
<template>
  <el-form :model="formData" :rules="formRules" ref="formRef" label-width="auto">
    <el-row :gutter="20">
      <!-- 根据 span 配置使用 el-col 布局 -->
      <el-col :span="field.span || 24" v-for="每个字段">
        <el-form-item :label="field.label" :prop="field.field">
          <!-- 根据 type 渲染对应的 Element Plus 组件 -->
        </el-form-item>
      </el-col>
    </el-row>
    <!-- 提交/重置按钮 -->
  </el-form>
</template>
```

### 3. 组件类型映射
| type | Element Plus 组件 |
|------|------------------|
| input | `<el-input>` |
| textarea | `<el-input type="textarea">` |
| select | `<el-select>` + `<el-option>` |
| radio | `<el-radio-group>` + `<el-radio>` |
| checkbox | `<el-checkbox-group>` + `<el-checkbox>` |
| switch | `<el-switch>` |
| date | `<el-date-picker type="date">` |
| datetime | `<el-date-picker type="datetime">` |
| number | `<el-input-number>` |
| cascader | `<el-cascader>` |
| upload | `<el-upload>` |

### 4. TypeScript 类型
- 根据字段配置自动推导 `formData` 的类型接口
- 类型推导规则：
  - `input` / `textarea` / `date` / `datetime` → `string`
  - `number` → `number`
  - `switch` → `boolean`
  - `select` / `radio` → 根据 options 中 value 的类型
  - `checkbox` → `Array<对应 value 类型>`
  - `cascader` → `Array<string | number>`
  - `upload` → `Array<any>`
- 导出接口命名为 `I{组件名}Form`

### 5. 验证规则
- `required: true` 的字段自动生成必填规则
- 自动设置合理的 trigger（input 类型用 `blur`，select 类型用 `change`）
- 合并用户自定义 rules

### 6. 条件显示
- 如果字段配置了 `showWhen`，使用 `v-if` 控制显示
- 条件基于 `formData` 中其他字段的值

### 7. 暴露方法
组件通过 `defineExpose` 暴露以下方法：
- `validate(): Promise<boolean>` — 触发表单校验
- `resetFields(): void` — 重置表单
- `getFormData(): 表单类型` — 获取当前表单数据
- `setFormData(data: Partial<表单类型>): void` — 设置表单数据

### 8. 事件
组件通过 `defineEmits` 定义以下事件：
- `submit(data: 表单类型)` — 提交表单时触发
- `reset()` — 重置表单时触发

## 示例

### 输入 JSON
```json
[
  { "field": "name", "label": "姓名", "type": "input", "required": true, "placeholder": "请输入姓名", "span": 12 },
  { "field": "age", "label": "年龄", "type": "number", "required": true, "span": 12, "props": { "min": 0, "max": 150 } },
  { "field": "gender", "label": "性别", "type": "radio", "options": [{ "label": "男", "value": "male" }, { "label": "女", "value": "female" }] },
  { "field": "role", "label": "角色", "type": "select", "required": true, "options": [{ "label": "管理员", "value": "admin" }, { "label": "用户", "value": "user" }] },
  { "field": "enabled", "label": "启用", "type": "switch", "defaultValue": true },
  { "field": "remark", "label": "备注", "type": "textarea", "placeholder": "请输入备注", "showWhen": { "field": "role", "value": "admin" } }
]
```

### 期望输出

生成 `src/components/XxxForm.vue` 文件，包含：
- 完整的 TypeScript 类型定义
- 响应式表单数据（含默认值）
- 表单验证规则
- 条件显示逻辑
- 提交和重置功能
- `defineExpose` 暴露的方法

## 注意事项
- 确保项目已安装 `element-plus` 依赖，如未安装需提示用户
- 如果项目未全局注册 Element Plus，在组件中按需导入所用组件
- 生成的代码应可直接运行，无需额外修改
- 遵循 Element Plus 最新 API（兼容 v2.x）
- 表单布局默认使用 `el-row` / `el-col` 栅格系统
