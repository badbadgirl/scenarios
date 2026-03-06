# Vue3 表单组件自动生成

基于 Vue 3 + TypeScript + Vite + Element Plus 的表单组件自动生成项目。通过 Kiro Skill 配置 JSON，即可自动生成带完整校验、类型定义的 Vue3 表单组件。

## 技术栈

- Vue 3.5
- TypeScript 5.9
- Vite 7.3
- Element Plus 2.13

## 快速开始

```bash
# 切换 Node 版本（需要 nvm）
nvm use 22.21.0

# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 预览生产构建
npm run preview
```

启动后访问 http://localhost:5173

## 项目结构

```
scenario1/
├── src/
│   ├── components/
│   │   ├── UserForm.vue        # 表单组件（由 Skill 生成）
│   │   └── types.ts            # 表单类型定义
│   ├── assets/
│   │   └── vue.svg
│   ├── App.vue                 # 主应用，引用 UserForm 组件
│   ├── main.ts                 # 入口文件，引入 Element Plus 样式
│   ├── style.css               # 全局样式
│   └── env.d.ts                # 环境类型声明
├── public/
│   └── vite.svg
├── skills/
│   └── skill.md                # Kiro Skill 配置文件
├── index.html
├── package.json
├── vite.config.ts
├── tsconfig.json
├── tsconfig.app.json
└── tsconfig.node.json
```

## Kiro Skill 使用方法

本项目包含一个 Kiro Skill（`skills/skill.md`），用于根据 JSON 配置自动生成 Vue3 表单组件。

### 使用步骤

1. 在 Kiro 中打开本项目
2. 提供表单字段配置 JSON，要求生成表单组件
3. Skill 会自动生成包含完整功能的 `.vue` 组件文件和对应的 TypeScript 类型文件

### 配置 JSON 示例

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

### 支持的组件类型

| type | Element Plus 组件 | TypeScript 类型 |
|------|------------------|----------------|
| input | `<el-input>` | `string` |
| textarea | `<el-input type="textarea">` | `string` |
| select | `<el-select>` | 根据 options |
| radio | `<el-radio-group>` | 根据 options |
| checkbox | `<el-checkbox-group>` | `Array` |
| switch | `<el-switch>` | `boolean` |
| date | `<el-date-picker type="date">` | `string` |
| datetime | `<el-date-picker type="datetime">` | `string` |
| number | `<el-input-number>` | `number` |
| cascader | `<el-cascader>` | `Array` |
| upload | `<el-upload>` | `Array` |

### 生成组件的功能

生成的组件包含：

- TypeScript 接口类型定义（`I{组件名}Form`）
- 响应式表单数据（含默认值）
- Element Plus 表单校验规则
- `el-row` / `el-col` 栅格布局
- `showWhen` 条件显示逻辑
- `defineEmits`：`submit` 和 `reset` 事件
- `defineExpose`：`validate()`、`resetFields()`、`getFormData()`、`setFormData()` 方法

## 当前示例

项目中已包含一个生成好的 `UserForm` 组件，包含以下字段：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | input | 是 | 姓名 |
| age | number | 是 | 年龄（0-150） |
| gender | radio | 否 | 性别（男/女） |
| role | select | 是 | 角色（管理员/用户） |
| enabled | switch | 否 | 启用状态，默认开启 |
| remark | textarea | 否 | 备注，仅角色为管理员时显示 |




