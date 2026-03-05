<template>
  <div class="buffer-analysis">
    <el-form label-position="top" size="small">
      <el-form-item label="缓冲分析">
        <div style="color:#aaa;font-size:12px;margin-bottom:8px">在地图上点击选取中心点，设置缓冲半径生成缓冲区</div>
        <el-row :gutter="8">
          <el-col :span="14">
            <el-input-number v-model="bufferRadius" :min="100" :max="100000" :step="100" size="small" style="width:100%" />
          </el-col>
          <el-col :span="10">
            <el-select v-model="bufferUnit" size="small" style="width:100%">
              <el-option label="米" value="meters" />
              <el-option label="千米" value="kilometers" />
            </el-select>
          </el-col>
        </el-row>
        <el-button type="primary" @click="startBufferPick" style="width:100%;margin-top:8px">
          <el-icon><Aim /></el-icon> 点击地图选取中心点
        </el-button>
      </el-form-item>

      <el-divider />

      <el-form-item label="叠加分析">
        <div style="color:#aaa;font-size:12px;margin-bottom:8px">绘制两个多边形区域，计算交集/并集/差集</div>
        <el-button-group style="width:100%;display:flex">
          <el-button :type="overlayStep === 1 ? 'primary' : 'default'" @click="startOverlayDraw(1)" style="flex:1">
            绘制区域A
          </el-button>
          <el-button :type="overlayStep === 2 ? 'primary' : 'default'" @click="startOverlayDraw(2)" :disabled="overlayStep < 1" style="flex:1">
            绘制区域B
          </el-button>
        </el-button-group>
      </el-form-item>

      <el-form-item v-if="overlayStep >= 2">
        <el-button-group style="width:100%;display:flex">
          <el-button type="success" @click="doOverlay('intersect')" style="flex:1">交集</el-button>
          <el-button type="warning" @click="doOverlay('union')" style="flex:1">并集</el-button>
          <el-button type="info" @click="doOverlay('difference')" style="flex:1">差集</el-button>
        </el-button-group>
      </el-form-item>

      <el-form-item v-if="analysisResult">
        <div class="result-box">
          <div class="result-title">分析结果</div>
          <div class="result-value">{{ analysisResult }}</div>
        </div>
      </el-form-item>

      <el-divider />
      <el-button type="danger" @click="clearAll" style="width:100%">
        <el-icon><Delete /></el-icon> 清除所有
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
import * as turf from '@turf/turf'

const props = defineProps<{ viewer: Viewer }>()

const bufferRadius = ref(1000)
const bufferUnit = ref('meters')
const overlayStep = ref(0)
const analysisResult = ref('')

let handler: ScreenSpaceEventHandler | null = null
const entityIds: string[] = []
const polygonA: number[][] = []
const polygonB: number[][] = []

function startBufferPick() {
  stopHandler()
  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)
  handler.setInputAction((click: { position: Cartesian2 }) => {
    const ray = props.viewer.camera.getPickRay(click.position)
    if (!ray) return
    const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
    if (!cartesian) return

    const carto = Cartographic.fromCartesian(cartesian)
    const lng = CesiumMath.toDegrees(carto.longitude)
    const lat = CesiumMath.toDegrees(carto.latitude)

    const point = turf.point([lng, lat])
    const radius = bufferUnit.value === 'kilometers' ? bufferRadius.value : bufferRadius.value / 1000
    const buffered = turf.buffer(point, radius, { units: 'kilometers' })

    if (buffered && buffered.geometry) {
      const coords = buffered.geometry.coordinates[0]
      const positions = (coords as number[][]).map((c) => Cartesian3.fromDegrees(c[0], c[1]))

      const id = `buffer_${Date.now()}`
      props.viewer.entities.add({
        id,
        polygon: {
          hierarchy: new PolygonHierarchy(positions),
          material: Color.BLUE.withAlpha(0.3),
          outline: true, outlineColor: Color.BLUE
        }
      })
      entityIds.push(id)

      const area = turf.area(buffered)
      analysisResult.value = `缓冲区面积: ${area > 1e6 ? (area / 1e6).toFixed(4) + ' km²' : area.toFixed(2) + ' m²'}`
    }

    stopHandler()
  }, ScreenSpaceEventType.LEFT_CLICK)
}

function startOverlayDraw(step: number) {
  stopHandler()
  overlayStep.value = step
  const pts: Cartesian3[] = []

  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)
  handler.setInputAction((click: { position: Cartesian2 }) => {
    const ray = props.viewer.camera.getPickRay(click.position)
    if (!ray) return
    const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
    if (!cartesian) return
    pts.push(cartesian)
  }, ScreenSpaceEventType.LEFT_CLICK)

  handler.setInputAction(() => {
    if (pts.length < 3) return
    const coords = pts.map(p => {
      const c = Cartographic.fromCartesian(p)
      return [CesiumMath.toDegrees(c.longitude), CesiumMath.toDegrees(c.latitude)]
    })
    coords.push(coords[0])

    if (step === 1) {
      polygonA.length = 0
      polygonA.push(...coords)
    } else {
      polygonB.length = 0
      polygonB.push(...coords)
    }

    const color = step === 1 ? Color.RED.withAlpha(0.3) : Color.GREEN.withAlpha(0.3)
    const outlineColor = step === 1 ? Color.RED : Color.GREEN
    const id = `overlay_${step}_${Date.now()}`
    props.viewer.entities.add({
      id,
      polygon: {
        hierarchy: new PolygonHierarchy(pts),
        material: color,
        outline: true, outlineColor
      }
    })
    entityIds.push(id)
    stopHandler()

    if (step === 1) overlayStep.value = 2
  }, ScreenSpaceEventType.RIGHT_CLICK)
}

function doOverlay(op: string) {
  if (polygonA.length < 4 || polygonB.length < 4) return

  const a = turf.polygon([polygonA])
  const b = turf.polygon([polygonB])
  let result: any = null

  try {
    if (op === 'intersect') result = turf.intersect(turf.featureCollection([a, b]))
    else if (op === 'union') result = turf.union(turf.featureCollection([a, b]))
    else if (op === 'difference') result = turf.difference(turf.featureCollection([a, b]))
  } catch (e) {
    analysisResult.value = '计算失败，请重新绘制区域'
    return
  }

  if (result && result.geometry && result.geometry.type === 'Polygon') {
    const coords = (result.geometry as GeoJSON.Polygon).coordinates[0]
    const positions = coords.map(c => Cartesian3.fromDegrees(c[0], c[1]))
    const id = `overlay_result_${Date.now()}`
    props.viewer.entities.add({
      id,
      polygon: {
        hierarchy: new PolygonHierarchy(positions),
        material: Color.YELLOW.withAlpha(0.5),
        outline: true, outlineColor: Color.YELLOW
      }
    })
    entityIds.push(id)

    const area = turf.area(result)
    const opName = op === 'intersect' ? '交集' : op === 'union' ? '并集' : '差集'
    analysisResult.value = `${opName}面积: ${area > 1e6 ? (area / 1e6).toFixed(4) + ' km²' : area.toFixed(2) + ' m²'}`
  } else if (result && result.geometry && result.geometry.type === 'MultiPolygon') {
    const multiCoords = (result.geometry as GeoJSON.MultiPolygon).coordinates
    multiCoords.forEach((polyCoords, i) => {
      const positions = polyCoords[0].map(c => Cartesian3.fromDegrees(c[0], c[1]))
      const id = `overlay_result_${Date.now()}_${i}`
      props.viewer.entities.add({
        id,
        polygon: {
          hierarchy: new PolygonHierarchy(positions),
          material: Color.YELLOW.withAlpha(0.5),
          outline: true, outlineColor: Color.YELLOW
        }
      })
      entityIds.push(id)
    })
    const area = turf.area(result)
    const opName = op === 'intersect' ? '交集' : op === 'union' ? '并集' : '差集'
    analysisResult.value = `${opName}面积: ${area > 1e6 ? (area / 1e6).toFixed(4) + ' km²' : area.toFixed(2) + ' m²'}`
  } else {
    analysisResult.value = '无结果（区域可能不相交）'
  }
}

function stopHandler() {
  if (handler) { handler.destroy(); handler = null }
}

function clearAll() {
  entityIds.forEach(id => props.viewer.entities.removeById(id))
  entityIds.length = 0
  polygonA.length = 0
  polygonB.length = 0
  overlayStep.value = 0
  analysisResult.value = ''
  stopHandler()
}

onBeforeUnmount(() => { clearAll() })
</script>

<style scoped>
.buffer-analysis { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.result-box {
  background: rgba(0,0,0,0.3); border-radius: 6px; padding: 10px; width: 100%;
}
.result-title { color: #409eff; font-size: 12px; margin-bottom: 6px; }
.result-value { color: #67c23a; font-size: 14px; font-weight: 600; }
</style>
