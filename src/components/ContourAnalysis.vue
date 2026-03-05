<template>
  <div class="contour-analysis">
    <el-form label-position="top" size="small">
      <el-form-item label="高程轮廓分析">
        <div style="color:#aaa;font-size:12px;margin-bottom:8px">在地图上绘制分析区域，生成等高线和高程色带</div>
      </el-form-item>
      <el-form-item label="等高距 (m)">
        <el-input-number v-model="contourInterval" :min="5" :max="500" :step="5" size="small" style="width:100%" />
      </el-form-item>
      <el-form-item label="显示模式">
        <el-radio-group v-model="displayMode" size="small">
          <el-radio-button value="contour">等高线</el-radio-button>
          <el-radio-button value="colorband">高程色带</el-radio-button>
          <el-radio-button value="both">两者</el-radio-button>
        </el-radio-group>
      </el-form-item>
      <el-form-item label="采样密度">
        <el-slider v-model="gridSize" :min="10" :max="50" :step="5" />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="startDraw" style="width:100%">
          <el-icon><Edit /></el-icon> 绘制分析区域 (右键结束)
        </el-button>
      </el-form-item>
      <el-form-item v-if="elevationStats">
        <div class="result-box">
          <div class="result-title">高程统计</div>
          <div class="info-row">最高点: {{ elevationStats.max }} m</div>
          <div class="info-row">最低点: {{ elevationStats.min }} m</div>
          <div class="info-row">平均高程: {{ elevationStats.avg }} m</div>
          <div class="info-row">高差: {{ elevationStats.range }} m</div>
          <div class="info-row">等高线数: {{ elevationStats.contourCount }} 条</div>
        </div>
      </el-form-item>
      <el-form-item v-if="elevationStats">
        <div class="result-box">
          <div class="result-title">高程色标</div>
          <div class="color-legend">
            <div v-for="(item, idx) in colorLegend" :key="idx" class="legend-item">
              <div class="legend-color" :style="{ background: item.color }"></div>
              <span>{{ item.label }}</span>
            </div>
          </div>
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

const contourInterval = ref(50)
const displayMode = ref('both')
const gridSize = ref(20)
const elevationStats = ref<{
  max: string; min: string; avg: string; range: string; contourCount: number
} | null>(null)
const colorLegend = ref<{ color: string; label: string }[]>([])

let handler: ScreenSpaceEventHandler | null = null
const entityIds: string[] = []

const elevColors = [
  [0, 100, 0], [34, 139, 34], [144, 238, 144], [255, 255, 0],
  [255, 165, 0], [255, 69, 0], [139, 69, 19], [255, 255, 255]
]

function getElevColor(h: number, minH: number, maxH: number): Color {
  const range = maxH - minH || 1
  const t = Math.min(1, Math.max(0, (h - minH) / range))
  const idx = t * (elevColors.length - 1)
  const i = Math.floor(idx)
  const f = idx - i
  const c1 = elevColors[Math.min(i, elevColors.length - 1)]
  const c2 = elevColors[Math.min(i + 1, elevColors.length - 1)]
  return new Color(
    (c1[0] + f * (c2[0] - c1[0])) / 255,
    (c1[1] + f * (c2[1] - c1[1])) / 255,
    (c1[2] + f * (c2[2] - c1[2])) / 255, 0.6
  )
}

function getColorHex(h: number, minH: number, maxH: number): string {
  const range = maxH - minH || 1
  const t = Math.min(1, Math.max(0, (h - minH) / range))
  const idx = t * (elevColors.length - 1)
  const i = Math.floor(idx)
  const f = idx - i
  const c1 = elevColors[Math.min(i, elevColors.length - 1)]
  const c2 = elevColors[Math.min(i + 1, elevColors.length - 1)]
  const r = Math.round(c1[0] + f * (c2[0] - c1[0]))
  const g = Math.round(c1[1] + f * (c2[1] - c1[1]))
  const b = Math.round(c1[2] + f * (c2[2] - c1[2]))
  return `rgb(${r},${g},${b})`
}

function startDraw() {
  clearAll()
  const pts: Cartesian3[] = []
  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)
  handler.setInputAction((click: { position: Cartesian2 }) => {
    const ray = props.viewer.camera.getPickRay(click.position)
    if (!ray) return
    const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
    if (!cartesian) return
    pts.push(cartesian)
    const id = `contour_pt_${Date.now()}_${pts.length}`
    props.viewer.entities.add({
      id, position: cartesian,
      point: { pixelSize: 8, color: Color.YELLOW, outlineColor: Color.BLACK, outlineWidth: 1 }
    })
    entityIds.push(id)
  }, ScreenSpaceEventType.LEFT_CLICK)
  handler.setInputAction(() => {
    if (pts.length < 3) return
    if (handler) { handler.destroy(); handler = null }
    performAnalysis(pts)
  }, ScreenSpaceEventType.RIGHT_CLICK)
}

function inPoly(x: number, y: number, poly: { lng: number; lat: number }[]): boolean {
  let inside = false
  for (let i = 0, j = poly.length - 1; i < poly.length; j = i++) {
    const xi = poly[i].lng, yi = poly[i].lat
    const xj = poly[j].lng, yj = poly[j].lat
    const intersect = ((yi > y) !== (yj > y)) && (x < (xj - xi) * (y - yi) / (yj - yi) + xi)
    if (intersect) inside = !inside
  }
  return inside
}

function performAnalysis(pts: Cartesian3[]) {
  const coords = pts.map(p => {
    const c = Cartographic.fromCartesian(p)
    return { lng: CesiumMath.toDegrees(c.longitude), lat: CesiumMath.toDegrees(c.latitude) }
  })
  const lngs = coords.map(c => c.lng), lats = coords.map(c => c.lat)
  const minLng = Math.min(...lngs), maxLng = Math.max(...lngs)
  const minLat = Math.min(...lats), maxLat = Math.max(...lats)
  const n = gridSize.value
  const dLng = (maxLng - minLng) / n, dLat = (maxLat - minLat) / n
  const grid: number[][] = []
  let maxH = -Infinity, minH = Infinity, totalH = 0, count = 0

  for (let i = 0; i <= n; i++) {
    grid[i] = []
    for (let j = 0; j <= n; j++) {
      const sLng = minLng + i * dLng, sLat = minLat + j * dLat
      const h = props.viewer.scene.globe.getHeight(Cartographic.fromDegrees(sLng, sLat)) || 0
      grid[i][j] = h
      if (inPoly(sLng, sLat, coords)) {
        if (h > maxH) maxH = h
        if (h < minH) minH = h
        totalH += h; count++
      }
    }
  }
  if (count === 0) return
  const avgH = totalH / count

  if (displayMode.value === 'colorband' || displayMode.value === 'both') {
    for (let i = 0; i < n; i++) {
      for (let j = 0; j < n; j++) {
        const sLng = minLng + (i + 0.5) * dLng, sLat = minLat + (j + 0.5) * dLat
        if (!inPoly(sLng, sLat, coords)) continue
        const h = grid[i][j]
        const id = `contour_cell_${Date.now()}_${i}_${j}`
        props.viewer.entities.add({
          id,
          polygon: {
            hierarchy: new PolygonHierarchy(Cartesian3.fromDegreesArray([
              minLng + i * dLng, minLat + j * dLat,
              minLng + (i+1) * dLng, minLat + j * dLat,
              minLng + (i+1) * dLng, minLat + (j+1) * dLat,
              minLng + i * dLng, minLat + (j+1) * dLat
            ])),
            material: getElevColor(h, minH, maxH)
          }
        })
        entityIds.push(id)
      }
    }
  }

  let contourCount = 0
  if (displayMode.value === 'contour' || displayMode.value === 'both') {
    const startH = Math.ceil(minH / contourInterval.value) * contourInterval.value
    for (let level = startH; level <= maxH; level += contourInterval.value) {
      contourCount++
      const cPts: Cartesian3[] = []
      for (let i = 0; i < n; i++) {
        for (let j = 0; j < n; j++) {
          const edges: number[][] = [
            [grid[i][j], grid[i+1][j], minLng+i*dLng, minLat+j*dLat, minLng+(i+1)*dLng, minLat+j*dLat],
            [grid[i+1][j], grid[i+1][j+1], minLng+(i+1)*dLng, minLat+j*dLat, minLng+(i+1)*dLng, minLat+(j+1)*dLat],
            [grid[i][j+1], grid[i+1][j+1], minLng+i*dLng, minLat+(j+1)*dLat, minLng+(i+1)*dLng, minLat+(j+1)*dLat],
            [grid[i][j], grid[i][j+1], minLng+i*dLng, minLat+j*dLat, minLng+i*dLng, minLat+(j+1)*dLat]
          ]
          for (const e of edges) {
            if ((e[0] <= level && e[1] > level) || (e[1] <= level && e[0] > level)) {
              const t = (level - e[0]) / (e[1] - e[0])
              const pL = e[2] + t * (e[4] - e[2])
              const pA = e[3] + t * (e[5] - e[3])
              if (inPoly(pL, pA, coords)) cPts.push(Cartesian3.fromDegrees(pL, pA, level))
            }
          }
        }
      }
      if (cPts.length >= 2) {
        const sorted = sortPts(cPts)
        const id = `contour_line_${Date.now()}_${level}`
        props.viewer.entities.add({ id, polyline: { positions: sorted, width: 2, material: Color.WHITE } })
        entityIds.push(id)
      }
    }
  }

  elevationStats.value = {
    max: maxH.toFixed(1), min: minH.toFixed(1), avg: avgH.toFixed(1),
    range: (maxH - minH).toFixed(1), contourCount
  }
  colorLegend.value = []
  for (let i = 0; i <= 6; i++) {
    const h = minH + (i / 6) * (maxH - minH)
    colorLegend.value.push({ color: getColorHex(h, minH, maxH), label: h.toFixed(0) + ' m' })
  }
}

function sortPts(pts: Cartesian3[]): Cartesian3[] {
  if (pts.length <= 2) return pts
  const sorted: Cartesian3[] = [pts[0]]
  const rem = [...pts.slice(1)]
  while (rem.length > 0) {
    const last = sorted[sorted.length - 1]
    let ni = 0, nd = Cartesian3.distanceSquared(last, rem[0])
    for (let i = 1; i < rem.length; i++) {
      const d = Cartesian3.distanceSquared(last, rem[i])
      if (d < nd) { nd = d; ni = i }
    }
    sorted.push(rem[ni]); rem.splice(ni, 1)
  }
  return sorted
}

function clearAll() {
  entityIds.forEach(id => props.viewer.entities.removeById(id))
  entityIds.length = 0
  elevationStats.value = null
  colorLegend.value = []
  if (handler) { handler.destroy(); handler = null }
}

onBeforeUnmount(() => { clearAll() })
</script>

<style scoped>
.contour-analysis { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.result-box { background: rgba(0,0,0,0.3); border-radius: 6px; padding: 10px; width: 100%; }
.result-title { color: #409eff; font-size: 12px; margin-bottom: 6px; }
.info-row { color: #e0e0e0; font-size: 13px; margin: 3px 0; }
.color-legend { display: flex; flex-direction: column; gap: 4px; margin-top: 6px; }
.legend-item { display: flex; align-items: center; gap: 8px; font-size: 12px; color: #ccc; }
.legend-color { width: 24px; height: 12px; border-radius: 2px; }
</style>