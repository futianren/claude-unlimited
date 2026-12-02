<script setup lang="ts">
/**
 * 404 页：与全站同一套 PageShell（顶栏 / 页脚 / 助手），正文是单屏恢复构图，
 * 不走营销页「eyebrow + H1 + 分节 h2」那套路——避免 section-y-lg 掏空首屏。
 * Cloudflare Pages 用 dist/404.html 兜未命中路由；本组件也会作为 theme.NotFound 挂到 SPA。
 */
import { computed, onMounted, ref } from 'vue'
import { inBrowser } from 'vitepress'
import PageShell from './PageShell.vue'

type Hint = { href: string; label: string }
type Entry = { text: string; link: string; blurb: string }

/**
 * 迷路时真正高价值的落点（刻意不做完整站图：顶栏已有导航，这里只给 6 个恢复出口）。
 * 顺序：买 / 学 / 查 → 自助后台。
 */
const entries: Entry[] = [
  { text: '套餐定价', link: '/pricing', blurb: '档位、价格与退款说明' },
  { text: '使用教程', link: '/guide', blurb: 'Claude Code / Cursor 等接入' },
  { text: '模型广场', link: '/models', blurb: '可用模型与 model ID' },
  { text: '知识库', link: '/knowledge', blurb: '原理、排错与进阶文章' },
  { text: '常见问题', link: '/faq', blurb: '开通、限速、退款问答' },
  { text: '管理后台', link: '/console', blurb: '兑换卡密、提取 Key、查用量' },
]

const pathname = ref('')
onMounted(() => {
  if (inBrowser) pathname.value = window.location.pathname || ''
})

/**
 * 从错误路径猜用户意图。先剥掉历史上污染过的
 * /Documents/.../site/docs/ 前缀，再按关键字匹配正式路由。
 */
function guessTarget(raw: string): Hint | null {
  let p = raw.toLowerCase()
  const marker = '/site/docs/'
  const idx = p.indexOf(marker)
  if (idx >= 0) {
    const rest = p.slice(idx + marker.length).replace(/\.html$/, '')
    p = rest ? `/${rest}` : '/'
  }
  if (p === '/' || p === '') return { href: '/', label: '首页' }

  const rules: Array<[RegExp, string, string]> = [
    [/pric|unlimited|套餐/, '/pricing', '套餐定价'],
    [/guide|教程|\/cc(?:\/|$)|\/cli|desktop|codex|workbuddy|cursor/, '/guide', '使用教程'],
    [/knowledge|知识/, '/knowledge', '知识库'],
    [/faq|问题/, '/faq', '常见问题'],
    [/model/, '/models', '模型广场'],
    [/console|后台/, '/console', '管理后台'],
    [/agency|代理/, '/agency', 'Token 代理'],
    [/contact|联系/, '/contact', '联系我们'],
    [/about|terms|privacy/, '/about', '关于我们'],
  ]
  for (const [re, href, label] of rules) {
    if (re.test(p)) return { href, label }
  }
  return null
}

const hint = computed(() => (pathname.value ? guessTarget(pathname.value) : null))

const shortPath = computed(() => {
  const p = pathname.value
  if (!p || p.length < 48) return p
  return `${p.slice(0, 22)}…${p.slice(-18)}`
})

/** 猜中的落点若已在精选入口里，就不再重复占一格 */
const linkEntries = computed(() => {
  if (!hint.value) return entries
  return entries.filter((e) => e.link !== hint.value!.href)
})
</script>

<template>
  <!-- 不传 title：自己画单屏构图，避开 PageShell 营销页头 + 分节 h2 间距 -->
  <PageShell slug="404">
    <section class="cu-404" aria-labelledby="cu-404-title">
      <p class="cu-404__code" aria-hidden="true">404</p>
      <h1 id="cu-404-title" class="cu-404__title">页面不存在</h1>
      <p class="cu-404__lead">
        这个地址没有对应页面，可能是链接写错了，或内容已经挪走。
        从下面按钮继续，或挑一个常用入口。
      </p>

      <div class="cu-404__actions">
        <a
          v-if="hint"
          class="cu-btn cu-btn--primary cu-btn--md"
          :href="hint.href"
          data-cta="404_hint"
        >
          打开{{ hint.label }}
        </a>
        <a
          class="cu-btn cu-btn--md"
          :class="hint ? 'cu-btn--ghost' : 'cu-btn--primary'"
          href="/"
          data-cta="404_home"
        >
          返回首页
        </a>
      </div>

      <p v-if="hint" class="cu-404__hint" role="status">
        根据路径判断，你可能在找
        <strong>{{ hint.label }}</strong>
        <span v-if="shortPath" class="cu-404__path"> · {{ shortPath }}</span>
      </p>
      <p v-else-if="shortPath" class="cu-404__hint cu-404__hint--muted">
        请求路径
        <span class="cu-404__path">{{ shortPath }}</span>
      </p>

      <nav class="cu-404__nav" aria-label="常用入口">
        <p class="cu-404__nav-label">常用入口</p>
        <ul class="cu-404__entries">
          <li v-for="e in linkEntries" :key="e.link">
            <a :href="e.link" data-cta="404_entry">
              <span class="cu-404__entries__name">{{ e.text }}</span>
              <span class="cu-404__entries__blurb">{{ e.blurb }}</span>
            </a>
          </li>
        </ul>
      </nav>
    </section>
  </PageShell>
</template>
