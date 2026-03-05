<template>
  <div class="compare-tool">
    <el-form label-position="top" size="small">
      <el-form-item label="卷帘模式">
        <el-radio-group v-model="splitMode" @change="onModeChange">
          <el-radio-button value="none">关闭</el-radio-button>
          <el-radio-button value="horizontal">水平卷帘</el-radio-button>
          <el-radio-button value="vertical">垂直卷帘</el-radio-button>
        </el-radio-group>
      </el-form-item>

      <el-form-item v-if="splitMode !== 'none'" label="卷帘位置">
        <el-slider v-model="splitPosition" :min="0" :max="100" :step="1"
          @input="updateSplitPosition" />
      </el-form-item>

      <el-divider />

      <el-form-item label="对比分析">
        <el-button :type="isComparing ? 'danger' : 'primary'" @click="toggleCompare" style="width:100%">
          {{ isComparing ? '关闭双屏对比' : '开启双屏对比' }}
        </el-button>
      </el-form-item>

      <div v-if="splitMode !== 'none'" class="tip-box">
        <el-icon><InfoFilled /></el-icon>
        <span>拖动滑块或在地图上拖拽分割线来对比不同图层</span>
      </div>
    </el-form>
  </div>
</template>

<script setup lang="ts">
import { ref, onBeforeUnmount } from 'vue'
import { ImageryLayer, SplitDirection } from 'cesium'
import type { Viewer } from 'cesium'

const props = defineProps<{ viewer: Viewer }>()

const splitMode = ref('none')
const splitPosition = ref(50)
const isComparing = ref(false)

let splitHandler: (() => void) | null = null

function onModeChange(mode: string) {
  const v = props.viewer
  const layers = v.imageryLayers

  if (mode === 'none') {
    for (let i = 0; i < layers.length; i++) {
      layers.get(i).splitDirection = SplitDirection.NONE
    }
    v.scene.splitPosition = 0.5
    removeSplitLine()
    return
  }

  if (layers.length >= 1) {
    layers.get(0).splitDirection = SplitDirection.LEFT
    if (layers.length >= 2) {
      layers.get(1).splitDirection = SplitDirection.RIGHT
    }
  }

  updateSplitPosition(splitPosition.value)
  addSplitLine()
}

function updateSplitPosition(val: number) {
  props.viewer.scene.splitPosition = val / 100
  updateSplitLinePosition()
}

function addSplitLine() {
  removeSplitLine()
  const container = props.viewer.container as HTMLElement
  const line = document.createElement('div')
  line.id = 'cesium-split-line'
  line.style.cssText = `
    position: absolute;
    ${splitMode.value === 'horizontal' ? 'top: 0; height: 100%; width: 3px; cursor: ew-resize;' : 'left: 0; width: 100%; height: 3px; cursor: ns-resize;'}
    background: #409eff;
    z-index: 999;
    pointer-events: auto;
  `
  container.appendChild(line)
  updateSplitLinePosition()

  let isDragging = false
  line.addEventListener('mousedown', () => { isDragging = true })
  const moveHandler = (e: MouseEvent) => {
    if (!isDragging) return
    const rect = container.getBoundingClientRect()
    if (splitMode.value === 'horizontal') {
      splitPosition.value = Math.round(((e.clientX - rect.left) / rect.width) * 100)
    } else {
      splitPosition.value = Math.round(((e.clientY - rect.top) / rect.height) * 100)
    }
    updateSplitPosition(splitPosition.value)
  }
  const upHandler = () => { isDragging = false }

  document.addEventListener('mousemove', moveHandler)
  document.addEventListener('mouseup', upHandler)

  splitHandler = () => {
    document.removeEventListener('mousemove', moveHandler)
    document.removeEventListener('mouseup', upHandler)
  }
}

function updateSplitLinePosition() {
  const line = document.getElementById('cesium-split-line')
  if (!line) return
  if (splitMode.value === 'horizontal') {
    line.style.left = `${splitPosition.value}%`
  } else {
    line.style.top = `${splitPosition.value}%`
  }
}

function removeSplitLine() {
  const line = document.getElementById('cesium-split-line')
  if (line) line.remove()
  if (splitHandler) {
    splitHandler()
    splitHandler = null
  }
}

function toggleCompare() {
  isComparing.value = !isComparing.value
  if (isComparing.value) {
    splitMode.value = 'horizontal'
    onModeChange('horizontal')
  } else {
    splitMode.value = 'none'
    onModeChange('none')
  }
}

onBeforeUnmount(() => {
  splitMode.value = 'none'
  onModeChange('none')
})
</script>

<style scoped>
.compare-tool { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.tip-box {
  display: flex; align-items: flex-start; gap: 6px;
  background: rgba(64,158,255,0.1); border-radius: 6px;
  padding: 8px 10px; font-size: 12px; color: #aaa; margin-top: 8px;
}
</style>
