<template>
  <div class="measure-tool">
    <el-form label-position="top" size="small">
      <el-form-item label="测量工具">
        <el-button-group style="width:100%;display:flex">
          <el-button :type="currentTool === 'distance' ? 'primary' : 'default'" @click="startMeasure('distance')" style="flex:1">
            距离
          </el-button>
          <el-button :type="currentTool === 'area' ? 'primary' : 'default'" @click="startMeasure('area')" style="flex:1">
            面积
          </el-button>
          <el-button :type="currentTool === 'volume' ? 'primary' : 'default'" @click="startMeasure('volume')" style="flex:1">
            体积
          </el-button>
        </el-button-group>
      </el-form-item>

      <el-form-item label="剖切工具">
        <el-button-group style="width:100%;display:flex">
          <el-button :type="currentTool === 'profileH' ? 'primary' : 'default'" @click="startProfile('profileH')" style="flex:1">
            水平剖切
          </el-button>
          <el-button :type="currentTool === 'profileV' ? 'primary' : 'default'" @click="startProfile('profileV')" style="flex:1">
            垂直剖切
          </el-button>
        </el-button-group>
      </el-form-item>

      <el-form-item v-if="currentTool === 'profileH'">
        <div style="margin-bottom:8px">
          <span style="color:#aaa;font-size:12px">剖切高度 (m)</span>
        </div>
        <el-slider v-model="clipHeight" :min="-500" :max="5000" :step="10"
          show-input @change="updateClipPlane" />
      </el-form-item>

      <el-divider />

      <el-form-item v-if="measureResult">
        <div class="result-box">
          <div class="result-title">测量结果</div>
          <div class="result-value">{{ measureResult }}</div>
        </div>
      </el-form-item>

      <el-form-item v-if="profileData.length > 0">
        <div class="result-box">
          <div class="result-title">剖面数据</div>
          <div class="profile-chart">
            <canvas ref="profileCanvas" width="300" height="150"></canvas>
          </div>
        </div>
      </el-form-item>

      <el-button type="danger" @click="clearAll" style="width:100%">
        <el-icon><Delete /></el-icon> 清除所有
      </el-button>
    </el-form>
  </div>
</template>

<script setup lang="ts">
import { ref, onBeforeUnmount, watch, nextTick } from 'vue'
import {
  Cartesian3, Cartographic, Math as CesiumMath, Color,
  ScreenSpaceEventHandler, ScreenSpaceEventType,
  HeightReference, ClippingPlane, ClippingPlaneCollection,
  Entity, PolylineGraphics, PolygonGraphics, PointGraphics,
  Ellipsoid, LabelGraphics, Cartesian2,
  VerticalOrigin, HorizontalOrigin, LabelStyle as CesiumLabelStyle
} from 'cesium'
import type { Viewer } from 'cesium'

const props = defineProps<{ viewer: Viewer }>()

const currentTool = ref('')
const measureResult = ref('')
const clipHeight = ref(100)
const profileData = ref<{ dist: number; height: number }[]>([])
const profileCanvas = ref<HTMLCanvasElement>()

let handler: ScreenSpaceEventHandler | null = null
const positions: Cartesian3[] = []
const entityIds: string[] = []

function startMeasure(tool: string) {
  clearAll()
  currentTool.value = tool
  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)

  handler.setInputAction((click: { position: Cartesian2 }) => {
    const ray = props.viewer.camera.getPickRay(click.position)
    if (!ray) return
    const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
    if (!cartesian) return

    positions.push(cartesian)
    addPoint(cartesian)

    if (positions.length > 1) {
      if (tool === 'distance') {
        drawLine()
        calcDistance()
      } else if (tool === 'area' && positions.length >= 3) {
        drawPolygon()
        calcArea()
      } else if (tool === 'volume' && positions.length >= 3) {
        drawPolygon()
        calcVolume()
      }
    }
  }, ScreenSpaceEventType.LEFT_CLICK)

  handler.setInputAction(() => {
    if (handler) {
      handler.destroy()
      handler = null
    }
    if (tool === 'area' && positions.length >= 3) {
      drawPolygon()
      calcArea()
    }
    if (tool === 'volume' && positions.length >= 3) {
      drawPolygon()
      calcVolume()
    }
  }, ScreenSpaceEventType.RIGHT_CLICK)
}

function startProfile(type: string) {
  clearAll()
  currentTool.value = type

  if (type === 'profileH') {
    updateClipPlane(clipHeight.value)
    return
  }

  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)
  const linePoints: Cartesian3[] = []

  handler.setInputAction((click: { position: Cartesian2 }) => {
    const ray = props.viewer.camera.getPickRay(click.position)
    if (!ray) return
    const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
    if (!cartesian) return

    linePoints.push(cartesian)
    addPoint(cartesian)

    if (linePoints.length === 2) {
      if (handler) {
        handler.destroy()
        handler = null
      }
      generateProfile(linePoints[0], linePoints[1])
    }
  }, ScreenSpaceEventType.LEFT_CLICK)
}

function updateClipPlane(val: number) {
  const globe = props.viewer.scene.globe
  globe.clippingPlanes = new ClippingPlaneCollection({
    planes: [new ClippingPlane(new Cartesian3(0.0, 0.0, -1.0), -val)],
    edgeWidth: 2.0,
    edgeColor: Color.RED
  })
}

function generateProfile(start: Cartesian3, end: Cartesian3) {
  const startCarto = Cartographic.fromCartesian(start)
  const endCarto = Cartographic.fromCartesian(end)
  const count = 50
  const data: { dist: number; height: number }[] = []
  let totalDist = 0

  for (let i = 0; i <= count; i++) {
    const t = i / count
    const lng = startCarto.longitude + t * (endCarto.longitude - startCarto.longitude)
    const lat = startCarto.latitude + t * (endCarto.latitude - startCarto.latitude)
    const h = props.viewer.scene.globe.getHeight(new Cartographic(lng, lat)) || 0

    if (i > 0) {
      const prevLng = startCarto.longitude + (i - 1) / count * (endCarto.longitude - startCarto.longitude)
      const prevLat = startCarto.latitude + (i - 1) / count * (endCarto.latitude - startCarto.latitude)
      const dLng = (lng - prevLng) * 6371000 * Math.cos(lat)
      const dLat = (lat - prevLat) * 6371000
      totalDist += Math.sqrt(dLng * dLng + dLat * dLat)
    }

    data.push({ dist: Math.round(totalDist), height: Math.round(h * 10) / 10 })
  }

  profileData.value = data
  drawLine()

  nextTick(() => drawProfileChart())
}

function drawProfileChart() {
  const canvas = profileCanvas.value
  if (!canvas || profileData.value.length === 0) return

  const ctx = canvas.getContext('2d')
  if (!ctx) return

  const data = profileData.value
  const w = canvas.width
  const h = canvas.height
  const pad = 40

  ctx.clearRect(0, 0, w, h)
  ctx.fillStyle = '#1a1d23'
  ctx.fillRect(0, 0, w, h)

  const maxDist = Math.max(...data.map(d => d.dist))
  const maxH = Math.max(...data.map(d => d.height))
  const minH = Math.min(...data.map(d => d.height))
  const rangeH = maxH - minH || 1

  ctx.strokeStyle = '#444'
  ctx.lineWidth = 1
  ctx.beginPath()
  ctx.moveTo(pad, pad)
  ctx.lineTo(pad, h - pad)
  ctx.lineTo(w - 10, h - pad)
  ctx.stroke()

  ctx.fillStyle = '#aaa'
  ctx.font = '10px sans-serif'
  ctx.fillText(`${maxH.toFixed(0)}m`, 2, pad + 4)
  ctx.fillText(`${minH.toFixed(0)}m`, 2, h - pad + 4)
  ctx.fillText(`${(maxDist / 1000).toFixed(1)}km`, w - 40, h - pad + 12)

  const gradient = ctx.createLinearGradient(0, pad, 0, h - pad)
  gradient.addColorStop(0, 'rgba(64,158,255,0.6)')
  gradient.addColorStop(1, 'rgba(64,158,255,0.05)')

  ctx.beginPath()
  ctx.moveTo(pad, h - pad)
  data.forEach((d, i) => {
    const x = pad + (d.dist / maxDist) * (w - pad - 10)
    const y = h - pad - ((d.height - minH) / rangeH) * (h - 2 * pad)
    if (i === 0) ctx.lineTo(x, y)
    else ctx.lineTo(x, y)
  })
  ctx.lineTo(pad + (data[data.length - 1].dist / maxDist) * (w - pad - 10), h - pad)
  ctx.closePath()
  ctx.fillStyle = gradient
  ctx.fill()

  ctx.strokeStyle = '#409eff'
  ctx.lineWidth = 2
  ctx.beginPath()
  data.forEach((d, i) => {
    const x = pad + (d.dist / maxDist) * (w - pad - 10)
    const y = h - pad - ((d.height - minH) / rangeH) * (h - 2 * pad)
    if (i === 0) ctx.moveTo(x, y)
    else ctx.lineTo(x, y)
  })
  ctx.stroke()
}

function addPoint(position: Cartesian3) {
  const id = `measure_pt_${Date.now()}_${Math.random()}`
  props.viewer.entities.add({
    id,
    position,
    point: { pixelSize: 8, color: Color.YELLOW, outlineColor: Color.BLACK, outlineWidth: 1 }
  })
  entityIds.push(id)
}

function drawLine() {
  const id = `measure_line_${Date.now()}`
  props.viewer.entities.add({
    id,
    polyline: {
      positions: [...positions],
      width: 3,
      material: Color.CYAN
    }
  })
  entityIds.push(id)
}

function drawPolygon() {
  const id = `measure_poly_${Date.now()}`
  props.viewer.entities.add({
    id,
    polygon: {
      hierarchy: { positions: [...positions] } as any,
      material: Color.CYAN.withAlpha(0.3),
      outline: true,
      outlineColor: Color.CYAN
    }
  })
  entityIds.push(id)
}

function calcDistance() {
  let total = 0
  for (let i = 1; i < positions.length; i++) {
    total += Cartesian3.distance(positions[i - 1], positions[i])
  }
  if (total > 1000) {
    measureResult.value = `距离: ${(total / 1000).toFixed(3)} km`
  } else {
    measureResult.value = `距离: ${total.toFixed(2)} m`
  }
}

function calcArea() {
  if (positions.length < 3) return
  const coords = positions.map(p => {
    const c = Cartographic.fromCartesian(p)
    return { lng: CesiumMath.toDegrees(c.longitude), lat: CesiumMath.toDegrees(c.latitude) }
  })

  let area = 0
  const n = coords.length
  for (let i = 0; i < n; i++) {
    const j = (i + 1) % n
    area += coords[i].lng * coords[j].lat
    area -= coords[j].lng * coords[i].lat
  }
  area = Math.abs(area) / 2

  const avgLat = coords.reduce((s, c) => s + c.lat, 0) / n
  const mPerDeg = 111320
  const areaM2 = area * mPerDeg * mPerDeg * Math.cos(avgLat * Math.PI / 180)

  if (areaM2 > 1000000) {
    measureResult.value = `面积: ${(areaM2 / 1000000).toFixed(4)} km²`
  } else {
    measureResult.value = `面积: ${areaM2.toFixed(2)} m²`
  }
}

function calcVolume() {
  if (positions.length < 3) return
  calcArea()
  const heights = positions.map(p => Cartographic.fromCartesian(p).height)
  const minH = Math.min(...heights)
  const maxH = Math.max(...heights)
  const avgH = heights.reduce((s, h) => s + h, 0) / heights.length
  const approxVol = parseFloat(measureResult.value.replace(/[^0-9.]/g, '')) * (avgH - minH)
  measureResult.value += ` | 估算体积: ${approxVol.toFixed(2)} m³ (参考高差: ${(maxH - minH).toFixed(1)}m)`
}

function clearAll() {
  entityIds.forEach(id => props.viewer.entities.removeById(id))
  entityIds.length = 0
  positions.length = 0
  measureResult.value = ''
  profileData.value = []
  currentTool.value = ''
  const globe = props.viewer.scene.globe
  if (globe.clippingPlanes) {
    globe.clippingPlanes.removeAll()
    globe.clippingPlanes = undefined as any
  }
  if (handler) {
    handler.destroy()
    handler = null
  }
}

onBeforeUnmount(() => {
  clearAll()
})
</script>

<style scoped>
.measure-tool { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.result-box {
  background: rgba(0,0,0,0.3);
  border-radius: 6px;
  padding: 10px;
  width: 100%;
}
.result-title { color: #409eff; font-size: 12px; margin-bottom: 6px; }
.result-value { color: #67c23a; font-size: 14px; font-weight: 600; word-break: break-all; }
.profile-chart { margin-top: 8px; }
</style>
