<template>
  <div class="sun-analysis">
    <el-form label-position="top" size="small">
      <el-form-item label="日照分析">
        <div style="color:#aaa;font-size:12px;margin-bottom:8px">设置日期时间，模拟太阳位置和光照效果</div>
        <el-date-picker v-model="analysisDate" type="date" placeholder="选择日期"
          style="width:100%" size="small" />
      </el-form-item>

      <el-form-item label="时间">
        <el-slider v-model="timeHour" :min="0" :max="24" :step="0.5"
          :format-tooltip="formatTime" @input="updateSunPosition" />
        <div style="text-align:center;color:#409eff;font-size:14px;font-weight:600">
          {{ formatTime(timeHour) }}
        </div>
      </el-form-item>

      <el-form-item label="日照动画">
        <el-button-group style="width:100%;display:flex">
          <el-button :type="isAnimating ? 'danger' : 'primary'" @click="toggleAnimation" style="flex:1">
            {{ isAnimating ? '停止动画' : '播放日照变化' }}
          </el-button>
        </el-button-group>
        <el-slider v-model="animSpeed" :min="1" :max="20" :step="1" style="margin-top:8px"
          :format-tooltip="(v: number) => `${v}x速度`" />
      </el-form-item>

      <el-divider />

      <el-form-item label="阴影分析">
        <el-checkbox v-model="showShadows" @change="toggleShadows">显示阴影</el-checkbox>
        <el-checkbox v-model="softShadows" @change="toggleSoftShadows">柔和阴影</el-checkbox>
      </el-form-item>

      <el-form-item label="阴影暗度">
        <el-slider v-model="shadowDarkness" :min="0" :max="1" :step="0.05"
          @input="updateShadowDarkness" />
      </el-form-item>

      <el-form-item v-if="sunInfo">
        <div class="result-box">
          <div class="result-title">太阳信息</div>
          <div class="info-row">太阳高度角: {{ sunInfo.elevation.toFixed(1) }}°</div>
          <div class="info-row">太阳方位角: {{ sunInfo.azimuth.toFixed(1) }}°</div>
          <div class="info-row">光照强度: {{ sunInfo.intensity }}</div>
        </div>
      </el-form-item>
    </el-form>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { JulianDate, ShadowMap, ShadowMode } from 'cesium'
import type { Viewer } from 'cesium'

const props = defineProps<{ viewer: Viewer }>()

const analysisDate = ref(new Date())
const timeHour = ref(12)
const isAnimating = ref(false)
const animSpeed = ref(5)
const showShadows = ref(true)
const softShadows = ref(true)
const shadowDarkness = ref(0.3)
const sunInfo = ref<{ elevation: number; azimuth: number; intensity: string } | null>(null)

let animFrame: number | null = null

onMounted(() => {
  props.viewer.scene.globe.enableLighting = true
  toggleShadows(true)
  updateSunPosition(timeHour.value)
})

function formatTime(val: number): string {
  const hours = Math.floor(val)
  const mins = (val - hours) * 60
  return `${hours.toString().padStart(2, '0')}:${mins.toString().padStart(2, '0')}`
}

function updateSunPosition(hour: number) {
  const date = analysisDate.value || new Date()
  const d = new Date(date)
  d.setHours(Math.floor(hour), (hour % 1) * 60, 0, 0)

  const julianDate = JulianDate.fromDate(d)
  props.viewer.clock.currentTime = julianDate

  const elevation = calculateSunElevation(hour)
  const azimuth = calculateSunAzimuth(hour)

  sunInfo.value = {
    elevation,
    azimuth,
    intensity: elevation > 0 ? (elevation > 30 ? '强' : '中') : '无 (夜晚)'
  }
}

function calculateSunElevation(hour: number): number {
  const noon = 12
  const maxElevation = 65
  const diff = Math.abs(hour - noon)
  return maxElevation * Math.cos((diff / 12) * Math.PI / 2)
}

function calculateSunAzimuth(hour: number): number {
  return (hour / 24) * 360 - 180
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
  const animate = () => {
    if (!isAnimating.value) return
    timeHour.value += 0.02 * animSpeed.value
    if (timeHour.value >= 24) timeHour.value = 0
    updateSunPosition(timeHour.value)
    animFrame = requestAnimationFrame(animate)
  }
  animate()
}

function toggleShadows(val: boolean | string | number) {
  props.viewer.shadows = val as boolean
  if (val) {
    props.viewer.shadowMap.softShadows = softShadows.value
    props.viewer.shadowMap.darkness = shadowDarkness.value
  }
}

function toggleSoftShadows(val: boolean | string | number) {
  props.viewer.shadowMap.softShadows = val as boolean
}

function updateShadowDarkness(val: number) {
  props.viewer.shadowMap.darkness = val
}

onBeforeUnmount(() => {
  isAnimating.value = false
  if (animFrame) cancelAnimationFrame(animFrame)
})
</script>

<style scoped>
.sun-analysis { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.result-box {
  background: rgba(0,0,0,0.3); border-radius: 6px; padding: 10px; width: 100%;
}
.result-title { color: #409eff; font-size: 12px; margin-bottom: 6px; }
.info-row { color: #e0e0e0; font-size: 13px; margin: 3px 0; }
.el-checkbox { color: #c0c4cc; display: block; margin: 4px 0; }
</style>
