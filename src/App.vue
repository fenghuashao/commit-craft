<script setup lang="ts">
import { ref, onMounted } from 'vue'
import OpenAI from 'openai'

const apiKey = ref('')
const diff = ref('')
const commitStyle = ref('conventional')
const generatedMessage = ref('')
const loading = ref(false)
const error = ref('')

// 从localStorage加载API Key
onMounted(() => {
  const savedKey = localStorage.getItem('openai_api_key')
  if (savedKey) {
    apiKey.value = savedKey
  }
})

// 保存API Key到localStorage
const saveApiKey = () => {
  localStorage.setItem('openai_api_key', apiKey.value)
  alert('API Key 已保存！')
}

// 生成commit message
const generateMessage = async () => {
  if (!apiKey.value) {
    error.value = '请先输入 OpenAI API Key'
    return
  }

  if (!diff.value.trim()) {
    error.value = '请输入 git diff 或改动描述'
    return
  }

  loading.value = true
  error.value = ''

  try {
    const openai = new OpenAI({
      apiKey: apiKey.value,
      dangerouslyAllowBrowser: true
    })

    const stylePrompt = commitStyle.value === 'conventional'
      ? '使用 Conventional Commits 规范（feat/fix/docs/style/refactor/test/chore）'
      : '使用 Angular 提交规范'

    const response = await openai.chat.completions.create({
      model: 'gpt-3.5-turbo',
      messages: [
        {
          role: 'system',
          content: '你是一个Git提交信息生成专家。根据用户提供的git diff或改动描述，生成清晰、规范、简洁的commit message。'
        },
        {
          role: 'user',
          content: `${stylePrompt}\n\n改动内容：\n${diff.value}`
        }
      ],
      temperature: 0.7,
      max_tokens: 200
    })

    generatedMessage.value = response.choices[0]?.message?.content || ''
  } catch (err: any) {
    error.value = `生成失败: ${err.message}`
  } finally {
    loading.value = false
  }
}

// 复制到剪贴板
const copyToClipboard = async () => {
  if (!generatedMessage.value) return
  
  try {
    await navigator.clipboard.writeText(generatedMessage.value)
    alert('已复制到剪贴板！')
  } catch (err) {
    error.value = '复制失败'
  }
}

// 清空
const clearAll = () => {
  diff.value = ''
  generatedMessage.value = ''
  error.value = ''
}
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-purple-50">
    <!-- Header -->
    <header class="bg-white shadow-sm">
      <div class="max-w-6xl mx-auto px-4 py-6">
        <h1 class="text-3xl font-bold text-gray-900">
          CommitCraft
        </h1>
        <p class="text-gray-600 mt-2">
          AI驱动的Git提交信息生成器
        </p>
      </div>
    </header>

    <!-- Main Content -->
    <main class="max-w-6xl mx-auto px-4 py-8">
      <!-- API Key Section -->
      <div class="bg-white rounded-xl shadow-lg p-6 mb-6">
        <h2 class="text-xl font-semibold mb-4">🔑 OpenAI API Key</h2>
        <div class="flex gap-4">
          <input
            v-model="apiKey"
            type="password"
            placeholder="sk-..."
            class="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none"
          />
          <button
            @click="saveApiKey"
            class="px-6 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors"
          >
            保存
          </button>
        </div>
        <p class="text-sm text-gray-500 mt-2">
          API Key 将保存在浏览器本地，不会上传到服务器
        </p>
      </div>

      <!-- Input Section -->
      <div class="bg-white rounded-xl shadow-lg p-6 mb-6">
        <h2 class="text-xl font-semibold mb-4">📝 输入改动内容</h2>
        
        <!-- Style Selector -->
        <div class="mb-4">
          <label class="block text-sm font-medium text-gray-700 mb-2">
            提交风格
          </label>
          <select
            v-model="commitStyle"
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none"
          >
            <option value="conventional">Conventional Commits (feat/fix/...)</option>
            <option value="angular">Angular 提交规范</option>
          </select>
        </div>

        <!-- Diff Input -->
        <div class="mb-4">
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Git Diff 或改动描述
          </label>
          <textarea
            v-model="diff"
            placeholder="粘贴 git diff 输出，或描述你的改动..."
            class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none h-48 font-mono text-sm"
          ></textarea>
        </div>

        <!-- Error Message -->
        <div v-if="error" class="mb-4 p-3 bg-red-50 border border-red-200 text-red-700 rounded-lg">
          {{ error }}
        </div>

        <!-- Buttons -->
        <div class="flex gap-4">
          <button
            @click="generateMessage"
            :disabled="loading"
            class="flex-1 px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors disabled:opacity-50 disabled:cursor-not-allowed font-medium"
          >
            {{ loading ? '生成中...' : '生成 Commit Message' }}
          </button>
          <button
            @click="clearAll"
            class="px-6 py-3 bg-gray-600 text-white rounded-lg hover:bg-gray-700 transition-colors"
          >
            清空
          </button>
        </div>
      </div>

      <!-- Output Section -->
      <div v-if="generatedMessage" class="bg-white rounded-xl shadow-lg p-6">
        <div class="flex justify-between items-center mb-4">
          <h2 class="text-xl font-semibold">✨ 生成的 Commit Message</h2>
          <button
            @click="copyToClipboard"
            class="px-4 py-2 bg-purple-600 text-white rounded-lg hover:bg-purple-700 transition-colors"
          >
            复制
          </button>
        </div>
        <div class="bg-gray-50 rounded-lg p-4 border border-gray-200">
          <pre class="whitespace-pre-wrap text-gray-800 font-mono text-sm">{{ generatedMessage }}</pre>
        </div>
      </div>

      <!-- Tips -->
      <div class="mt-8 bg-blue-50 border border-blue-200 rounded-xl p-6">
        <h3 class="text-lg font-semibold text-blue-900 mb-3">💡 使用技巧</h3>
        <ul class="text-blue-800 space-y-2 text-sm">
          <li>• <strong>提供详细信息</strong>：越详细的描述，生成的commit message越准确</li>
          <li>• <strong>使用git diff</strong>：直接粘贴 <code class="bg-blue-100 px-1 rounded">git diff</code> 输出效果更好</li>
          <li>• <strong>选择合适风格</strong>：根据项目规范选择Conventional Commits或Angular规范</li>
          <li>• <strong>保存API Key</strong>：避免每次都重新输入</li>
        </ul>
      </div>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t mt-12">
      <div class="max-w-6xl mx-auto px-4 py-6 text-center text-gray-600">
        <p>© 2026 CommitCraft. Made with ❤️ by 老蟹</p>
      </div>
    </footer>
  </div>
</template>
