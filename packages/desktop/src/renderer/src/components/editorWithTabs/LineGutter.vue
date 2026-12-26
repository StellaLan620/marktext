<template>
  <div
    class="line-gutter"
    aria-hidden="true"
  >
    <span
      v-for="row in visible"
      :key="row.line"
      :style="{ top: row.y + 'px' }"
    >{{ row.line }}</span>
  </div>
</template>

<script setup lang="ts">
import type { Muya } from '@muyajs/core'
import { onMounted, onBeforeUnmount, shallowRef, watch } from 'vue'

const props = defineProps<{ muya: Muya; viewport: HTMLElement; fileId?: string }>()
type Row = { line: number; y: number }
const visible = shallowRef<Row[]>([])
let rows: Row[] = []
let frame = 0
let timer = 0

function paint() {
  const { scrollTop, clientHeight } = props.viewport
  let low = 0
  let high = rows.length
  while (low < high) {
    const mid = (low + high) >>> 1
    if (rows[mid].y < scrollTop) low = mid + 1
    else high = mid
  }
  const next: Row[] = []
  for (let i = low; i < rows.length && rows[i].y < scrollTop + clientHeight; i++) {
    next.push({ line: rows[i].line, y: rows[i].y - scrollTop })
  }
  visible.value = next
}

function measure() {
  const { jsonState, scrollPage } = props.muya.editor
  const state = jsonState.getState()
  const blocks: HTMLElement[] = []
  // One serialization maps all editable blocks, including nested lists and table cells.
  scrollPage?.depthFirstTraverse((block) => {
    if (!block.isContent() || !block.domNode || block.blockName === 'language-input') return
    const path = block.path
    let target: unknown = state
    for (const key of path.slice(0, -1)) {
      if (!target || typeof target !== 'object') return
      target = (target as Record<string, unknown>)[key]
    }
    if (!target || typeof target !== 'object') return
    const holder = target as Record<string, unknown>
    const key = path[path.length - 1]
    const text = holder[key]
    if (typeof text !== 'string') return
    holder[key] = '\uE000' + blocks.length + '\uE001' + text
    blocks.push(block.domNode)
  })
  const source = jsonState.getMarkdownFromState(state)
  const origin = props.viewport.getBoundingClientRect().top - props.viewport.scrollTop
  const result: Row[] = []
  const range = document.createRange()
  let line = 1
  for (const match of source.matchAll(/\n|\uE000(\d+)\uE001/g)) {
    if (!match[1]) {
      line++
      continue
    }
    const el = blocks[Number(match[1])]
    if (!el || !el.getClientRects().length || result.at(-1)?.line === line) continue
    const rect = el.getBoundingClientRect()
    const height = parseFloat(getComputedStyle(el).lineHeight) || 22
    const add = (n: number, center: number) => {
      const y = center - origin
      if (!result.length || y - result[result.length - 1].y >= 10) result.push({ line: n, y })
    }
    add(line, rect.top + height / 2)
    const walker = document.createTreeWalker(el, NodeFilter.SHOW_TEXT)
    let offset = 0
    let node: Node | null
    while ((node = walker.nextNode())) {
      const text = node.nodeValue || ''
      for (let i = text.indexOf('\n'); i >= 0; i = text.indexOf('\n', i + 1)) {
        range.setStart(node, i)
        range.setEnd(node, i + 1)
        const box = range.getBoundingClientRect()
        offset++
        if (box.height) add(line + offset, box.top + box.height / 2 + height)
      }
    }
  }
  rows = result
  paint()
}

function schedule() {
  if (timer) return
  timer = window.setTimeout(() => {
    timer = 0
    measure()
  }, 60)
}
function scroll() {
  cancelAnimationFrame(frame)
  frame = requestAnimationFrame(paint)
}
const resize = new ResizeObserver(schedule)
const changes = new MutationObserver(schedule)
watch(() => props.fileId, schedule)
onMounted(() => {
  const root = props.viewport
  root.addEventListener('scroll', scroll)
  resize.observe(root)
  resize.observe(root.querySelector('.mu-container') || root)
  changes.observe(root, { childList: true, characterData: true, subtree: true })
  schedule()
})
onBeforeUnmount(() => {
  props.viewport.removeEventListener('scroll', scroll)
  resize.disconnect()
  changes.disconnect()
  clearTimeout(timer)
  cancelAnimationFrame(frame)
})
</script>

<style scoped>
.line-gutter {
  position: absolute;
  inset: 0 auto 0 0;
  width: 5ch;
  overflow: hidden;
  pointer-events: none;
  user-select: none;
  font: 12px/1.2 Consolas, monospace;
  color: var(--editorColor);
  opacity: 0.6;
}
.line-gutter span {
  position: absolute;
  right: 6px;
  transform: translateY(-50%);
}
</style>
