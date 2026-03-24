<template>
  <div class="app">
    <header class="header">
      <div class="header-inner">
        <div class="logo">
          <span class="logo-icon">🔥</span>
          <span class="logo-text">GitHub 热榜</span>
        </div>
        <div class="header-meta">
          <span class="update-time" v-if="lastUpdated">{{ lastUpdated }} 更新</span>
          <button class="refresh-btn" @click="refresh" :disabled="loading">
            <span :class="{ spinning: loading }">↻</span>
            刷新
          </button>
        </div>
      </div>
    </header>

    <main class="main">
      <!-- 时间范围 Tabs -->
      <div class="tabs">
        <button
          v-for="tab in tabs"
          :key="tab.value"
          :class="['tab', { active: currentTab === tab.value }]"
          @click="switchTab(tab.value)"
        >
          {{ tab.label }}
        </button>
      </div>

      <!-- 语言筛选 -->
      <div class="lang-filter">
        <button
          v-for="lang in languages"
          :key="lang"
          :class="['lang-btn', { active: currentLang === lang }]"
          @click="switchLang(lang)"
        >
          <span v-if="lang !== 'All'" class="lang-dot" :style="{ background: langColor(lang) }"></span>
          {{ lang === 'All' ? '全部语言' : lang }}
        </button>
      </div>

      <!-- 加载中 -->
      <div v-if="loading" class="loading">
        <div class="spinner"></div>
        <p>正在拉取最新热榜…</p>
      </div>

      <!-- 错误 -->
      <div v-else-if="error" class="error-box">
        <p>⚠️ {{ error }}</p>
        <button @click="refresh">重试</button>
      </div>

      <!-- 列表 -->
      <div v-else class="repo-list">
        <a
          v-for="(repo, index) in filteredRepos"
          :key="repo.id"
          :href="repo.html_url"
          target="_blank"
          rel="noopener"
          class="repo-card"
        >
          <div class="rank">{{ index + 1 }}</div>
          <div class="repo-body">
            <div class="repo-header">
              <img :src="repo.owner.avatar_url" class="avatar" :alt="repo.owner.login" />
              <div class="repo-name">
                <span class="owner">{{ repo.owner.login }}</span>
                <span class="sep">/</span>
                <span class="name">{{ repo.name }}</span>
              </div>
              <div class="badges">
                <span v-if="repo.language" class="badge lang-badge">
                  <span class="lang-dot" :style="{ background: langColor(repo.language) }"></span>
                  {{ repo.language }}
                </span>
                <span v-if="repo.topics && repo.topics[0]" class="badge topic-badge"># {{ repo.topics[0] }}</span>
              </div>
            </div>
            <p class="description">{{ repo.description || '暂无描述' }}</p>
            <div class="repo-footer">
              <span class="stat">⭐ {{ formatNum(repo.stargazers_count) }}</span>
              <span class="stat">🍴 {{ formatNum(repo.forks_count) }}</span>
              <span class="stat updated">📅 {{ formatDate(repo.updated_at) }}</span>
            </div>
          </div>
        </a>

        <div v-if="filteredRepos.length === 0 && !loading" class="empty">
          该语言暂无数据，请切换其他语言
        </div>
      </div>
    </main>

    <footer class="footer">
      数据来自 GitHub Search API · 每日自动更新 ·
      <a href="https://github.com/trending" target="_blank">查看 GitHub 官方热榜</a>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const CACHE_KEY = 'gh_trending_cache'
const CACHE_TTL = 6 * 60 * 60 * 1000 // 6小时

const tabs = [
  { label: '今日', value: 'daily' },
  { label: '本周', value: 'weekly' },
  { label: '本月', value: 'monthly' },
]

const languages = ['All', 'Python', 'TypeScript', 'JavaScript', 'Go', 'Rust', 'Java', 'C++', 'C', 'Shell']

const repos = ref([])
const loading = ref(false)
const error = ref('')
const currentTab = ref('daily')
const currentLang = ref('All')
const lastUpdated = ref('')

const filteredRepos = computed(() => {
  if (currentLang.value === 'All') return repos.value
  return repos.value.filter(r => r.language === currentLang.value)
})

function getDateQuery(tab) {
  const now = new Date()
  const d = new Date(now)
  if (tab === 'daily') d.setDate(d.getDate() - 1)
  else if (tab === 'weekly') d.setDate(d.getDate() - 7)
  else d.setMonth(d.getMonth() - 1)
  return d.toISOString().split('T')[0]
}

function cacheKey(tab) {
  return `${CACHE_KEY}_${tab}_${new Date().toISOString().slice(0, 13)}`
}

async function fetchTrending(tab) {
  const key = cacheKey(tab)
  const cached = localStorage.getItem(key)
  if (cached) {
    try {
      const { data, ts } = JSON.parse(cached)
      if (Date.now() - ts < CACHE_TTL) return data
    } catch {}
  }

  const since = getDateQuery(tab)
  const url = `https://api.github.com/search/repositories?q=created:>${since}&sort=stars&order=desc&per_page=30`
  const res = await fetch(url, {
    headers: { Accept: 'application/vnd.github.v3+json' }
  })
  if (!res.ok) throw new Error(`GitHub API 返回 ${res.status}，请稍后重试`)
  const json = await res.json()
  const data = json.items || []
  localStorage.setItem(key, JSON.stringify({ data, ts: Date.now() }))
  return data
}

async function load(force = false) {
  loading.value = true
  error.value = ''
  try {
    if (force) localStorage.removeItem(cacheKey(currentTab.value))
    repos.value = await fetchTrending(currentTab.value)
    lastUpdated.value = new Date().toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' })
  } catch (e) {
    error.value = e.message
  } finally {
    loading.value = false
  }
}

function switchTab(tab) {
  currentTab.value = tab
  load()
}

function switchLang(lang) {
  currentLang.value = lang
}

function refresh() {
  load(true)
}

function formatNum(n) {
  if (n >= 1000) return (n / 1000).toFixed(1) + 'k'
  return n
}

function formatDate(s) {
  return new Date(s).toLocaleDateString('zh-CN')
}

const LANG_COLORS = {
  Python: '#3572A5', TypeScript: '#2b7489', JavaScript: '#f1e05a',
  Go: '#00ADD8', Rust: '#dea584', Java: '#b07219', 'C++': '#f34b7d',
  C: '#555555', Shell: '#89e051', Vue: '#41b883', Ruby: '#701516',
}

function langColor(lang) {
  return LANG_COLORS[lang] || '#8b949e'
}

onMounted(() => load())
</script>

<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --bg: #0d1117;
  --bg2: #161b22;
  --bg3: #21262d;
  --border: #30363d;
  --text: #e6edf3;
  --text2: #8b949e;
  --accent: #58a6ff;
  --green: #3fb950;
  --yellow: #d29922;
  font-size: 15px;
}

body { background: var(--bg); color: var(--text); font-family: -apple-system, 'Segoe UI', sans-serif; }

.app { min-height: 100vh; display: flex; flex-direction: column; }

/* Header */
.header { background: var(--bg2); border-bottom: 1px solid var(--border); position: sticky; top: 0; z-index: 10; }
.header-inner { max-width: 960px; margin: 0 auto; padding: 14px 16px; display: flex; align-items: center; justify-content: space-between; }
.logo { display: flex; align-items: center; gap: 8px; }
.logo-icon { font-size: 22px; }
.logo-text { font-size: 18px; font-weight: 700; color: var(--text); }
.header-meta { display: flex; align-items: center; gap: 10px; }
.update-time { font-size: 12px; color: var(--text2); }
.refresh-btn { background: var(--bg3); border: 1px solid var(--border); color: var(--text); padding: 5px 12px; border-radius: 6px; cursor: pointer; font-size: 13px; display: flex; align-items: center; gap: 5px; transition: background .2s; }
.refresh-btn:hover:not(:disabled) { background: var(--border); }
.refresh-btn:disabled { opacity: .5; cursor: default; }
.spinning { display: inline-block; animation: spin 1s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }

/* Main */
.main { max-width: 960px; margin: 0 auto; padding: 20px 16px; flex: 1; width: 100%; }

/* Tabs */
.tabs { display: flex; gap: 6px; margin-bottom: 14px; }
.tab { background: var(--bg2); border: 1px solid var(--border); color: var(--text2); padding: 6px 18px; border-radius: 20px; cursor: pointer; font-size: 13px; transition: all .2s; }
.tab:hover { border-color: var(--accent); color: var(--text); }
.tab.active { background: var(--accent); border-color: var(--accent); color: #fff; font-weight: 600; }

/* Lang filter */
.lang-filter { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 20px; }
.lang-btn { background: var(--bg2); border: 1px solid var(--border); color: var(--text2); padding: 4px 12px; border-radius: 14px; cursor: pointer; font-size: 12px; display: flex; align-items: center; gap: 5px; transition: all .2s; }
.lang-btn:hover { border-color: var(--accent); color: var(--text); }
.lang-btn.active { border-color: var(--accent); color: var(--accent); background: rgba(88,166,255,.1); }
.lang-dot { width: 8px; height: 8px; border-radius: 50%; display: inline-block; flex-shrink: 0; }

/* Loading */
.loading { text-align: center; padding: 60px 0; color: var(--text2); }
.spinner { width: 36px; height: 36px; border: 3px solid var(--border); border-top-color: var(--accent); border-radius: 50%; animation: spin 0.8s linear infinite; margin: 0 auto 12px; }

/* Error */
.error-box { text-align: center; padding: 40px; color: var(--yellow); background: var(--bg2); border-radius: 10px; }
.error-box button { margin-top: 12px; background: var(--bg3); border: 1px solid var(--border); color: var(--text); padding: 6px 16px; border-radius: 6px; cursor: pointer; }

/* Repo List */
.repo-list { display: flex; flex-direction: column; gap: 10px; }

.repo-card {
  display: flex; gap: 12px; background: var(--bg2); border: 1px solid var(--border);
  border-radius: 10px; padding: 16px; text-decoration: none; color: inherit;
  transition: border-color .2s, transform .15s;
}
.repo-card:hover { border-color: var(--accent); transform: translateY(-1px); }

.rank { font-size: 20px; font-weight: 800; color: var(--border); min-width: 32px; padding-top: 2px; text-align: center; }
.repo-card:nth-child(1) .rank { color: #ffd700; }
.repo-card:nth-child(2) .rank { color: #c0c0c0; }
.repo-card:nth-child(3) .rank { color: #cd7f32; }

.repo-body { flex: 1; min-width: 0; }
.repo-header { display: flex; align-items: center; flex-wrap: wrap; gap: 8px; margin-bottom: 8px; }
.avatar { width: 22px; height: 22px; border-radius: 50%; }
.repo-name { font-size: 15px; font-weight: 600; }
.owner { color: var(--text2); }
.sep { color: var(--border); margin: 0 1px; }
.name { color: var(--accent); }
.badges { display: flex; gap: 6px; flex-wrap: wrap; }
.badge { font-size: 11px; padding: 2px 8px; border-radius: 12px; border: 1px solid var(--border); display: flex; align-items: center; gap: 4px; }
.lang-badge { color: var(--text2); }
.topic-badge { color: var(--accent); border-color: rgba(88,166,255,.3); }

.description { font-size: 13px; color: var(--text2); line-height: 1.5; margin-bottom: 10px; overflow: hidden; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; }

.repo-footer { display: flex; gap: 16px; flex-wrap: wrap; }
.stat { font-size: 12px; color: var(--text2); }
.updated { margin-left: auto; }

.empty { text-align: center; padding: 40px; color: var(--text2); }

/* Footer */
.footer { text-align: center; padding: 20px; font-size: 12px; color: var(--text2); border-top: 1px solid var(--border); }
.footer a { color: var(--accent); text-decoration: none; }

@media (max-width: 600px) {
  .rank { display: none; }
  .updated { display: none; }
}
</style>
