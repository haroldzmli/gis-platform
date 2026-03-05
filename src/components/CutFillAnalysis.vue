<template>
  <div class="cutfill-analysis">
    <el-form label-position="top" size="small">
      <el-form-item label="填挖方分析">
        <div style="color:#aaa;font-size:12px;margin-bottom:8px">在地图上绘制分析区域，设置设计高程计算填挖方量</div>
      </el-form-item>

      <el-form-item label="设计高程 (m)">
        <el-input-number v-model="designElevation" :min="-100" :max="9000" :step="1"
          size="small" style="width:100%" />
      </el-form-item>

      <el-form-item label="采样密度">
        <el-select v-model="sampleDensity" size="small" style="width:100%">
          <el-option label="低 (10x10)" :value="10" />
          <el-option label="中 (20x20)" :value="20" />
          <el-option label="高 (30x30)" :value="30" />
        </el-select>
      </el-form-item>

      <el-form-item>
        <el-button type="primary" @click="startDraw" style="width:100%">
          <el-icon><Edit /></el-icon> 绘制分析区域 (右键结束)
        </el-button>
      </el-form-item>

      <el-form-item v-if="result">
        <div class="result-box">
          <div class="result-title">填挖方分析结果</div>
          <div class="info-row">分析区域面积: {{ result.area }} m²</div>
          <div class="info-row">设计高程: {{ designElevation }} m</div>
          <div class="info-row" style="color:#f56c6c">
            挖方量: {{ result.cutVolume }} m³
          </div>
          <div class="info-row" style="color:#67c23a">
            填方量: {{ result.fillVolume }} m³
          </div>
          <div class="info-row">
            净方量: {{ result.netVolume }} m³
            ({{ result.netVolume > 0 ? '需填方' : '需挖方' }})
          </div>
          <div class="info-row">最高点: {{ result.maxH }} m</div>
          <div class="info-row">最低点: {{ result.minH }} m</div>
          <div class="info-row">平均高程: {{ result.avgH }} m</div>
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

const designElevation = ref(100)
const sampleDensity = ref(20)
const result = ref<{
  area: string; cutVolume: string; fillVolume: string;
  netVolume: number; maxH: string; minH: string; avgH: string
} | null>(null)

let handler: ScreenSpaceEventHandler | null = null
const entityIds: string[] = []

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

    const id = `cutfill_pt_${Date.now()}_${pts.length}`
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

function performAnalysis(pts: Cartesian3[]) {
  const coords = pts.map(p => {
    const c = Cartographic.fromCartesian(p)
    return { lng: CesiumMath.toDegrees(c.longitude), lat: CesiumMath.toDegrees(c.latitude) }
  })

  const polyId = `cutfill_poly_${Date.now()}`
  props.viewer.entities.add({
    id: polyId,
    polygon: {
      hierarchy: new PolygonHierarchy(pts),
      material: Color.ORANGE.withAlpha(0.2),
      outline: true, outlineColor: Color.ORANGE
    }
  })
  entityIds.push(polyId)

  const lngs = coords.map(c => c.lng)
  const lats = coords.map(c => c.lat)
  const minLng = Math.min(...lngs)
  const maxLng = Math.max(...lngs)
  const minLat = Math.min(...lats)
  const maxLat = Math.max(...lats)

  const n = sampleDensity.value
  const dLng = (maxLng - minLng) / n
  const dLat = (maxLat - minLat) / n
  const cellArea = dLng * dLat * 111320 * 111320 * Math.cos(((minLat + maxLat) / 2) * Math.PI / 180)

  let cutVol = 0
  let fillVol = 0
  let totalH = 0
  let maxH = -Infinity
  let minH = Infinity
  let sampleCount = 0

  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n; j++) {
      const sLng = minLng + (i + 0.5) * dLng
      const sLat = minLat + (j + 0.5) * dLat

      if (!isPointInPolygon(sLng, sLat, coords)) continue

      const h = props.viewer.scene.globe.getHeight(Cartographic.fromDegrees(sLng, sLat)) || 0
      sampleCount++
      totalH += h
      if (h > maxH) maxH = h
      if (h < minH) minH = h

      const diff = designElevation.value - h
      if (diff > 0) {
        fillVol += diff * cellArea
      } else {
        cutVol += Math.abs(diff) * cellArea
      }

      const color = diff > 0 ? Color.GREEN.withAlpha(0.4) : Color.RED.withAlpha(0.4)
      const cellId = `cutfill_cell_${Date.now()}_${i}_${j}`
      props.viewer.entities.add({
        id: cellId,
        polygon: {
          hierarchy: new PolygonHierarchy(Cartesian3.fromDegreesArray([
            sLng - dLng / 2, sLat - dLat / 2,
            sLng + dLng / 2, sLat - dLat / 2,
            sLng + dLng / 2, sLat + dLat / 2,
            sLng - dLng / 2, sLat + dLat / 2
          ])),
          material: color,
          height: Math.min(h, designElevation.value),
          extrudedHeight: Math.max(h, designElevation.value)
        }
      })
      entityIds.push(cellId)
    }
  }

  const avgH = sampleCount > 0 ? totalH / sampleCount : 0
  const totalArea = sampleCount * cellArea

  result.value = {
    area: totalArea.toFixed(1),
    cutVolume: cutVol.toFixed(1),
    fillVolume: fillVol.toFixed(1),
    netVolume: Math.round(fillVol - cutVol),
    maxH: maxH === -Infinity ? '0' : maxH.toFixed(1),
    minH: minH === Infinity ? '0' : minH.toFixed(1),
    avgH: avgH.toFixed(1)
  }
}

function isPointInPolygon(x: number, y: number, polygon: { lng: number; lat: number }[]): boolean {
  let inside = false
  for (let i = 0, j = polygon.length - 1; i < polygon.length; j = i++) {
    const xi = polygon[i].lng, yi = polygon[i].lat
    const xj = polygon[j].lng, yj = polygon[j].lat
    const intersect = ((yi > y) !== (yj > y)) && (x < (xj - xi) * (y - yi) / (yj - yi) + xi)
    if (intersect) inside = !inside
  }
  return inside
}

function clearAll() {
  entityIds.forEach(id => props.viewer.entities.removeById(id))
  entityIds.length = 0
  result.value = null
  if (handler) { handler.destroy(); handler = null }
}

onBeforeUnmount(() => { clearAll() })
</script>

<style scoped>
.cutfill-analysis { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.result-box {
  background: rgba(0,0,0,0.3); border-radius: 6px; padding: 10px; width: 100%;
}
.result-title { color: #409eff; font-size: 12px; margin-bottom: 6px; }
.info-row { color: #e0e0e0; font-size: 13px; margin: 3px 0; }
</style>
