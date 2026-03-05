<template>
  <div class="viewshed-analysis">
    <el-form label-position="top" size="small">
      <el-form-item label="视域分析">
        <div style="color:#aaa;font-size:12px;margin-bottom:8px">在地图上点击设置观察点，分析可视范围</div>
      </el-form-item>

      <el-form-item label="观察参数">
        <el-row :gutter="8">
          <el-col :span="12">
            <div style="color:#aaa;font-size:12px;margin-bottom:4px">观察高度(m)</div>
            <el-input-number v-model="observerHeight" :min="1" :max="500" size="small" style="width:100%" />
          </el-col>
          <el-col :span="12">
            <div style="color:#aaa;font-size:12px;margin-bottom:4px">分析半径(m)</div>
            <el-input-number v-model="analysisRadius" :min="100" :max="50000" :step="100" size="small" style="width:100%" />
          </el-col>
        </el-row>
      </el-form-item>

      <el-form-item label="水平视角范围">
        <el-slider v-model="horizontalFov" range :min="0" :max="360" :step="1" />
        <div style="text-align:center;color:#aaa;font-size:12px">
          {{ horizontalFov[0] }}° - {{ horizontalFov[1] }}°
        </div>
      </el-form-item>

      <el-form-item label="垂直视角范围">
        <el-slider v-model="verticalFov" range :min="-90" :max="90" :step="1" />
        <div style="text-align:center;color:#aaa;font-size:12px">
          {{ verticalFov[0] }}° - {{ verticalFov[1] }}°
        </div>
      </el-form-item>

      <el-form-item>
        <el-button type="primary" @click="startViewshed" style="width:100%">
          <el-icon><Aim /></el-icon> 点击地图设置观察点
        </el-button>
      </el-form-item>

      <el-form-item v-if="viewshedResult">
        <div class="result-box">
          <div class="result-title">视域分析结果</div>
          <div class="info-row">观察点: {{ viewshedResult.position }}</div>
          <div class="info-row">可视区域: <span style="color:#67c23a">绿色区域</span></div>
          <div class="info-row">不可视区域: <span style="color:#f56c6c">红色区域</span></div>
          <div class="info-row">可视比例: {{ viewshedResult.visiblePercent }}%</div>
        </div>
      </el-form-item>

      <el-divider />
      <el-button type="danger" @click="clearAll" style="width:100%">
        <el-icon><Delete /></el-icon> 清除分析
      </el-button>
    </el-form>
  </div>
</template>

<script setup lang="ts">
import { ref, onBeforeUnmount } from 'vue'
import {
  Cartesian3, Cartographic, Math as CesiumMath, Color,
  ScreenSpaceEventHandler, ScreenSpaceEventType,
  PolygonHierarchy, Cartesian2
} from 'cesium'
import type { Viewer } from 'cesium'

const props = defineProps<{ viewer: Viewer }>()

const observerHeight = ref(10)
const analysisRadius = ref(5000)
const horizontalFov = ref([0, 360])
const verticalFov = ref([-30, 30])
const viewshedResult = ref<{ position: string; visiblePercent: number } | null>(null)

let handler: ScreenSpaceEventHandler | null = null
const entityIds: string[] = []

function startViewshed() {
  clearAll()
  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)

  handler.setInputAction((click: { position: Cartesian2 }) => {
    const ray = props.viewer.camera.getPickRay(click.position)
    if (!ray) return
    const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
    if (!cartesian) return

    if (handler) { handler.destroy(); handler = null }
    performViewshed(cartesian)
  }, ScreenSpaceEventType.LEFT_CLICK)
}

function performViewshed(observerPos: Cartesian3) {
  const carto = Cartographic.fromCartesian(observerPos)
  const lng = CesiumMath.toDegrees(carto.longitude)
  const lat = CesiumMath.toDegrees(carto.latitude)
  const obsHeight = (carto.height || 0) + observerHeight.value

  const id = `viewshed_obs_${Date.now()}`
  props.viewer.entities.add({
    id,
    position: Cartesian3.fromDegrees(lng, lat, obsHeight),
    point: { pixelSize: 12, color: Color.YELLOW, outlineColor: Color.BLACK, outlineWidth: 2 }
  })
  entityIds.push(id)

  const sectors = 36
  const startAngle = horizontalFov.value[0]
  const endAngle = horizontalFov.value[1]
  let visibleCount = 0
  let totalCount = 0

  for (let i = 0; i < sectors; i++) {
    const angle = startAngle + (i / sectors) * (endAngle - startAngle)
    const nextAngle = startAngle + ((i + 1) / sectors) * (endAngle - startAngle)

    const rad = (angle * Math.PI) / 180
    const nextRad = (nextAngle * Math.PI) / 180
    const dist = analysisRadius.value

    const meterPerDegLat = 111320
    const meterPerDegLng = 111320 * Math.cos((lat * Math.PI) / 180)

    const dLng1 = (dist * Math.sin(rad)) / meterPerDegLng
    const dLat1 = (dist * Math.cos(rad)) / meterPerDegLat
    const dLng2 = (dist * Math.sin(nextRad)) / meterPerDegLng
    const dLat2 = (dist * Math.cos(nextRad)) / meterPerDegLat

    const targetH1 = props.viewer.scene.globe.getHeight(
      Cartographic.fromDegrees(lng + dLng1, lat + dLat1)
    ) || 0
    const targetH2 = props.viewer.scene.globe.getHeight(
      Cartographic.fromDegrees(lng + dLng2, lat + dLat2)
    ) || 0

    const midDLng = (dLng1 + dLng2) / 2 * 0.5
    const midDLat = (dLat1 + dLat2) / 2 * 0.5
    const midH = props.viewer.scene.globe.getHeight(
      Cartographic.fromDegrees(lng + midDLng, lat + midDLat)
    ) || 0

    const isVisible = midH <= obsHeight + (targetH1 + targetH2) / 2 * 0.1 + 5

    totalCount++
    if (isVisible) visibleCount++

    const sectorPositions = [
      Cartesian3.fromDegrees(lng, lat, obsHeight),
      Cartesian3.fromDegrees(lng + dLng1, lat + dLat1, targetH1),
      Cartesian3.fromDegrees(lng + dLng2, lat + dLat2, targetH2)
    ]

    const sectorId = `viewshed_sector_${Date.now()}_${i}`
    props.viewer.entities.add({
      id: sectorId,
      polygon: {
        hierarchy: new PolygonHierarchy(sectorPositions),
        material: isVisible
          ? Color.GREEN.withAlpha(0.3)
          : Color.RED.withAlpha(0.3),
        outline: false
      }
    })
    entityIds.push(sectorId)
  }

  viewshedResult.value = {
    position: `${lng.toFixed(4)}°, ${lat.toFixed(4)}°`,
    visiblePercent: Math.round((visibleCount / totalCount) * 100)
  }
}

function clearAll() {
  entityIds.forEach(id => props.viewer.entities.removeById(id))
  entityIds.length = 0
  viewshedResult.value = null
  if (handler) { handler.destroy(); handler = null }
}

onBeforeUnmount(() => { clearAll() })
</script>

<style scoped>
.viewshed-analysis { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.result-box {
  background: rgba(0,0,0,0.3); border-radius: 6px; padding: 10px; width: 100%;
}
.result-title { color: #409eff; font-size: 12px; margin-bottom: 6px; }
.info-row { color: #e0e0e0; font-size: 13px; margin: 3px 0; }
</style>
