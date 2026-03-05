<template>
  <div class="flood-analysis">
    <el-form label-position="top" size="small">
      <el-form-item label="淹没分析">
        <div style="color:#aaa;font-size:12px;margin-bottom:8px">设置水位高度，模拟区域淹没效果</div>
      </el-form-item>

      <el-form-item label="水位高度 (m)">
        <el-slider v-model="waterLevel" :min="0" :max="maxWaterLevel" :step="1"
          show-input @input="updateFlood" />
      </el-form-item>

      <el-form-item label="最大水位">
        <el-input-number v-model="maxWaterLevel" :min="10" :max="10000" :step="100"
          size="small" style="width:100%" />
      </el-form-item>

      <el-form-item label="水面透明度">
        <el-slider v-model="waterAlpha" :min="0.1" :max="0.9" :step="0.05"
          @input="updateFloodColor" />
      </el-form-item>

      <el-form-item label="水面颜色">
        <el-color-picker v-model="waterColor" size="small" @change="updateFloodColor" />
      </el-form-item>

      <el-divider />

      <el-form-item label="淹没动画">
        <el-row :gutter="8">
          <el-col :span="8">
            <el-input-number v-model="animStart" :min="0" :max="maxWaterLevel" size="small" style="width:100%" />
          </el-col>
          <el-col :span="8">
            <el-input-number v-model="animEnd" :min="0" :max="maxWaterLevel" size="small" style="width:100%" />
          </el-col>
          <el-col :span="8">
            <el-button :type="isAnimating ? 'danger' : 'primary'" @click="toggleAnimation" size="small" style="width:100%">
              {{ isAnimating ? '停止' : '播放' }}
            </el-button>
          </el-col>
        </el-row>
      </el-form-item>

      <el-form-item>
        <div class="result-box">
          <div class="result-title">淹没信息</div>
          <div class="info-row">当前水位: {{ waterLevel }} m</div>
          <div class="info-row">淹没状态: {{ waterLevel > 0 ? '淹没中' : '未淹没' }}</div>
        </div>
      </el-form-item>

      <el-button type="danger" @click="clearFlood" style="width:100%">
        <el-icon><Delete /></el-icon> 清除淹没效果
      </el-button>
    </el-form>
  </div>
</template>

<script setup lang="ts">
import { ref, onBeforeUnmount } from 'vue'
import {
  Cartesian3, Color, Rectangle, Math as CesiumMath,
  Cartographic
} from 'cesium'
import type { Viewer } from 'cesium'

const props = defineProps<{ viewer: Viewer }>()

const waterLevel = ref(0)
const maxWaterLevel = ref(500)
const waterAlpha = ref(0.5)
const waterColor = ref('#1e90ff')
const animStart = ref(0)
const animEnd = ref(200)
const isAnimating = ref(false)

let floodEntityId = ''
let animFrame: number | null = null

function hexToColor(hex: string, alpha: number): Color {
  const r = parseInt(hex.slice(1, 3), 16) / 255
  const g = parseInt(hex.slice(3, 5), 16) / 255
  const b = parseInt(hex.slice(5, 7), 16) / 255
  return new Color(r, g, b, alpha)
}

function updateFlood(level: number) {
  const v = props.viewer

  if (floodEntityId) {
    v.entities.removeById(floodEntityId)
  }

  if (level <= 0) return

  const cameraPos = v.camera.positionCartographic
  const lng = CesiumMath.toDegrees(cameraPos.longitude)
  const lat = CesiumMath.toDegrees(cameraPos.latitude)
  const spread = Math.max(0.5, cameraPos.height / 111000)

  floodEntityId = `flood_${Date.now()}`
  v.entities.add({
    id: floodEntityId,
    rectangle: {
      coordinates: Rectangle.fromDegrees(
        lng - spread, lat - spread,
        lng + spread, lat + spread
      ),
      height: level,
      material: hexToColor(waterColor.value, waterAlpha.value),
      outline: true,
      outlineColor: hexToColor(waterColor.value, 0.8)
    }
  })
}

function updateFloodColor() {
  if (waterLevel.value > 0) {
    updateFlood(waterLevel.value)
  }
}

function toggleAnimation() {
  if (isAnimating.value) {
    isAnimating.value = false
    if (animFrame) {
      cancelAnimationFrame(animFrame)
      animFrame = null
    }
    return
  }

  isAnimating.value = true
  waterLevel.value = animStart.value

  const animate = () => {
    if (!isAnimating.value) return
    waterLevel.value += 0.5
    if (waterLevel.value >= animEnd.value) {
      waterLevel.value = animEnd.value
      isAnimating.value = false
      updateFlood(waterLevel.value)
      return
    }
    updateFlood(waterLevel.value)
    animFrame = requestAnimationFrame(animate)
  }
  animate()
}

function clearFlood() {
  isAnimating.value = false
  if (animFrame) cancelAnimationFrame(animFrame)
  waterLevel.value = 0
  if (floodEntityId) {
    props.viewer.entities.removeById(floodEntityId)
    floodEntityId = ''
  }
}

onBeforeUnmount(() => {
  clearFlood()
})
</script>

<style scoped>
.flood-analysis { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.result-box {
  background: rgba(0,0,0,0.3); border-radius: 6px; padding: 10px; width: 100%;
}
.result-title { color: #409eff; font-size: 12px; margin-bottom: 6px; }
.info-row { color: #e0e0e0; font-size: 13px; margin: 3px 0; }
</style>
