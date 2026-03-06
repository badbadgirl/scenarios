# Vue 3 + TypeScript + Vite

This template should help get you started developing with Vue 3 and TypeScript in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about the recommended Project Setup and IDE Support in the [Vue Docs TypeScript Guide](https://vuejs.org/guide/typescript/overview.html#project-setup).

# 场景一：Vue3表单组件自动生成

## 📝 功能说明

通过AI自动生成带完整校验的Vue3表单组件，包含TypeScript类型定义、Element Plus UI集成。

## 🚀 快速开始

```bash
# 安装依赖
npm install

# 运行开发服务器
npm run dev

# 访问
# http://localhost:5173
```

## 📂 项目结构

```
scenario-1-form-generator/
├── src/
│   ├── components/
│   │   ├── UserForm.vue       # AI生成的表单组件
│   │   └── TestForm.vue       # 测试页面
│   ├── App.vue                # 主应用
│   └── main.ts                # 入口文件
├── skills/
│   └── SKILL.md               # Claude Skill配置
├── package.json
├── vite.config.ts
└── tsconfig.json
```

## 💡 AI Skill使用方法

### 1. 上传Skill到Claude

将 `skills/SKILL.md` 文件上传到Claude.ai（在设置中或对话中上传）

### 2. 使用Skill生成组件

在Claude对话框中输入：

```
使用vue3-form-generator skill，根据以下配置生成表单组件：

{
  "formName": "UserForm",
  "fields": [
    {
      "fieldName": "username",
      "label": "用户名",
      "type": "input",
      "required": true,
      "rules": "minLength:3,maxLength:20"
    },
    {
      "fieldName": "email",
      "label": "邮箱",
      "type": "input",
      "required": true,
      "rules": "email"
    },
    {
      "fieldName": "age",
      "label": "年龄",
      "type": "number",
      "required": false,
      "rules": "min:18,max:100"
    },
    {
      "fieldName": "gender",
      "label": "性别",
      "type": "select",
      "required": true,
      "options": ["男", "女", "其他"]
    }
  ]
}
```

### 3. Claude会生成完整的组件代码

包含：
- ✅ TypeScript类型定义
- ✅ 表单校验规则
- ✅ Element Plus组件
- ✅ v-model双向绑定
- ✅ 提交/重置方法

## 🎯 核心特性

1. **自动化生成**：从JSON配置到完整组件，一键生成
2. **类型安全**：完整的TypeScript类型定义
3. **表单校验**：内置常用校验规则（必填、长度、邮箱等）
4. **UI美观**：Element Plus组件库集成
5. **可复用**：生成的组件可直接在项目中使用

## 📊 效率提升

- 传统开发：**3小时**（编写代码 + 调试 + 测试）
- AI辅助：**30分钟**（配置JSON + 微调）
- 效率提升：**83%** ⬆️

## 🔧 技术栈

- Vue 3.4+
- TypeScript 5.0+
- Element Plus 2.5+
- Vite 5.0+

