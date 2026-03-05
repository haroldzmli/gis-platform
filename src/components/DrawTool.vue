<template>
  <div class="draw-tool">
    <el-form label-position="top" size="small">
      <el-form-item label="绘制类型">
        <el-button-group style="width:100%;display:flex;flex-wrap:wrap;gap:4px">
          <el-button :type="drawType === 'point' ? 'primary' : 'default'" @click="startDraw('point')" style="flex:1">
            <el-icon><Location /></el-icon> 点
          </el-button>
          <el-button :type="drawType === 'line' ? 'primary' : 'default'" @click="startDraw('line')" style="flex:1">
            <el-icon><Share /></el-icon> 线
          </el-button>
          <el-button :type="drawType === 'polygon' ? 'primary' : 'default'" @click="startDraw('polygon')" style="flex:1">
            <el-icon><Files /></el-icon> 面
          </el-button>
          <el-button :type="drawType === 'rect' ? 'primary' : 'default'" @click="startDraw('rect')" style="flex:1">
            <el-icon><Grid /></el-icon> 矩形
          </el-button>
          <el-button :type="drawType === 'circle' ? 'primary' : 'default'" @click="startDraw('circle')" style="flex:1">
            <el-icon><Coin /></el-icon> 圆
          </el-button>
          <el-button :type="drawType === 'building' ? 'primary' : 'default'" @click="startDraw('building')" style="flex:1">
            <el-icon><OfficeBuilding /></el-icon> 建筑
          </el-button>
        </el-button-group>
      </el-form-item>

      <el-form-item label="标注样式">
        <el-row :gutter="8">
          <el-col :span="12">
            <div style="color:#aaa;font-size:12px;margin-bottom:4px">颜色</div>
            <el-color-picker v-model="drawColor" size="small" />
          </el-col>
          <el-col :span="12" v-if="drawType === 'building'">
            <div style="color:#aaa;font-size:12px;margin-bottom:4px">建筑高度(m)</div>
            <el-input-number v-model="buildingHeight" :min="5" :max="500" size="small" />
          </el-col>
        </el-row>
      </el-form-item>

      <el-form-item label="热点标注">
        <el-input v-model="hotspotLabel" placeholder="输入标注文字" size="small">
          <template #append>
            <el-button @click="startHotspot">添加</el-button>
          </template>
        </el-input>
      </el-form-item>

      <el-divider />

      <el-form-item label="已绘制对象">
        <div v-if="drawnItems.length === 0" style="color:#666;font-size:12px">暂无绘制对象</div>
        <div v-for="(item, idx) in drawnItems" :key="item.id" class="drawn-item">
          <span class="item-label">{{ item.name }}</span>
          <el-button text type="danger" size="small" @click="removeItem(idx)">
            <el-icon><Delete /></el-icon>
          </el-button>
        </div>
      </el-form-item>

      <el-button type="danger" @click="clearAll" style="width:100%">
        <el-icon><Delete /></el-icon> 清除所有标绘
      </el-button>
    </el-form>
  </div>
</template>

<script setup lang="ts">
import { ref, onBeforeUnmount } from 'vue'
import {
  Cartesian3, Cartographic, Math as CesiumMath, Color,
  ScreenSpaceEventHandler, ScreenSpaceEventType,
  HeightReference, PolygonHierarchy, Cartesian2,
  VerticalOrigin, NearFarScalar, LabelStyle as CesiumLabelStyle
} from 'cesium'
import type { Viewer } from 'cesium'

const props = defineProps<{ viewer: Viewer }>()

const drawType = ref('')
const drawColor = ref('#409eff')
const buildingHeight = ref(50)
const hotspotLabel = ref('')
const drawnItems = ref<{ id: string; name: string }[]>([])

let handler: ScreenSpaceEventHandler | null = null
const tempPositions: Cartesian3[] = []

function hexToColor(hex: string, alpha = 1): Color {
  const r = parseInt(hex.slice(1, 3), 16) / 255
  const g = parseInt(hex.slice(3, 5), 16) / 255
  const b = parseInt(hex.slice(5, 7), 16) / 255
  return new Color(r, g, b, alpha)
}

function startDraw(type: string) {
  stopDraw()
  drawType.value = type
  tempPositions.length = 0

  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)

  if (type === 'point') {
    handler.setInputAction((click: { position: Cartesian2 }) => {
      const ray = props.viewer.camera.getPickRay(click.position)
      if (!ray) return
      const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
      if (!cartesian) return
      addPointEntity(cartesian)
      stopDraw()
    }, ScreenSpaceEventType.LEFT_CLICK)
    return
  }

  if (type === 'circle') {
    let center: Cartesian3 | null = null
    handler.setInputAction((click: { position: Cartesian2 }) => {
      const ray = props.viewer.camera.getPickRay(click.position)
      if (!ray) return
      const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
      if (!cartesian) return
      if (!center) {
        center = cartesian
      } else {
        const radius = Cartesian3.distance(center, cartesian)
        addCircleEntity(center, radius)
        stopDraw()
      }
    }, ScreenSpaceEventType.LEFT_CLICK)
    return
  }

  if (type === 'rect') {
    let first: Cartesian3 | null = null
    handler.setInputAction((click: { position: Cartesian2 }) => {
      const ray = props.viewer.camera.getPickRay(click.position)
      if (!ray) return
      const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
      if (!cartesian) return
      if (!first) {
        first = cartesian
      } else {
        addRectEntity(first, cartesian)
        stopDraw()
      }
    }, ScreenSpaceEventType.LEFT_CLICK)
    return
  }

  handler.setInputAction((click: { position: Cartesian2 }) => {
    const ray = props.viewer.camera.getPickRay(click.position)
    if (!ray) return
    const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
    if (!cartesian) return
    tempPositions.push(cartesian)
  }, ScreenSpaceEventType.LEFT_CLICK)

  handler.setInputAction(() => {
    if (type === 'line' && tempPositions.length >= 2) {
      addLineEntity([...tempPositions])
    } else if ((type === 'polygon' || type === 'building') && tempPositions.length >= 3) {
      if (type === 'building') {
        addBuildingEntity([...tempPositions])
      } else {
        addPolygonEntity([...tempPositions])
      }
    }
    stopDraw()
  }, ScreenSpaceEventType.RIGHT_CLICK)
}

function startHotspot() {
  if (!hotspotLabel.value) return
  stopDraw()
  drawType.value = 'hotspot'
  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)
  handler.setInputAction((click: { position: Cartesian2 }) => {
    const ray = props.viewer.camera.getPickRay(click.position)
    if (!ray) return
    const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
    if (!cartesian) return
    addHotspotEntity(cartesian, hotspotLabel.value)
    stopDraw()
  }, ScreenSpaceEventType.LEFT_CLICK)
}

function addPointEntity(pos: Cartesian3) {
  const id = `draw_${Date.now()}`
  props.viewer.entities.add({
    id, position: pos,
    point: { pixelSize: 12, color: hexToColor(drawColor.value), outlineColor: Color.WHITE, outlineWidth: 2 }
  })
  drawnItems.value.push({ id, name: '标记点' })
}

function addLineEntity(pts: Cartesian3[]) {
  const id = `draw_${Date.now()}`
  props.viewer.entities.add({
    id,
    polyline: { positions: pts, width: 3, material: hexToColor(drawColor.value) }
  })
  drawnItems.value.push({ id, name: '线段' })
}

function addPolygonEntity(pts: Cartesian3[]) {
  const id = `draw_${Date.now()}`
  props.viewer.entities.add({
    id,
    polygon: {
      hierarchy: new PolygonHierarchy(pts),
      material: hexToColor(drawColor.value, 0.4),
      outline: true, outlineColor: hexToColor(drawColor.value)
    }
  })
  drawnItems.value.push({ id, name: '多边形' })
}

function addRectEntity(p1: Cartesian3, p2: Cartesian3) {
  const c1 = Cartographic.fromCartesian(p1)
  const c2 = Cartographic.fromCartesian(p2)
  const west = Math.min(CesiumMath.toDegrees(c1.longitude), CesiumMath.toDegrees(c2.longitude))
  const east = Math.max(CesiumMath.toDegrees(c1.longitude), CesiumMath.toDegrees(c2.longitude))
  const south = Math.min(CesiumMath.toDegrees(c1.latitude), CesiumMath.toDegrees(c2.latitude))
  const north = Math.max(CesiumMath.toDegrees(c1.latitude), CesiumMath.toDegrees(c2.latitude))
  const corners = Cartesian3.fromDegreesArray([west, south, east, south, east, north, west, north])
  const id = `draw_${Date.now()}`
  props.viewer.entities.add({
    id,
    polygon: {
      hierarchy: new PolygonHierarchy(corners),
      material: hexToColor(drawColor.value, 0.4),
      outline: true, outlineColor: hexToColor(drawColor.value)
    }
  })
  drawnItems.value.push({ id, name: '矩形' })
}

function addCircleEntity(center: Cartesian3, radius: number) {
  const id = `draw_${Date.now()}`
  props.viewer.entities.add({
    id, position: center,
    ellipse: {
      semiMinorAxis: radius, semiMajorAxis: radius,
      material: hexToColor(drawColor.value, 0.4),
      outline: true, outlineColor: hexToColor(drawColor.value)
    }
  })
  drawnItems.value.push({ id, name: `圆 (R=${Math.round(radius)}m)` })
}

function addBuildingEntity(pts: Cartesian3[]) {
  const id = `draw_${Date.now()}`
  props.viewer.entities.add({
    id,
    polygon: {
      hierarchy: new PolygonHierarchy(pts),
      material: hexToColor(drawColor.value, 0.7),
      extrudedHeight: buildingHeight.value,
      outline: true, outlineColor: Color.WHITE
    }
  })
  drawnItems.value.push({ id, name: `建筑 (${buildingHeight.value}m)` })
}

function addHotspotEntity(pos: Cartesian3, label: string) {
  const id = `draw_${Date.now()}`
  props.viewer.entities.add({
    id, position: pos,
    billboard: {
      image: createHotspotIcon(),
      width: 32, height: 32,
      verticalOrigin: VerticalOrigin.BOTTOM,
      scaleByDistance: new NearFarScalar(1000, 1, 50000, 0.3)
    },
    label: {
      text: label, font: '14px sans-serif',
      fillColor: Color.WHITE, outlineColor: Color.BLACK, outlineWidth: 2,
      style: CesiumLabelStyle.FILL_AND_OUTLINE,
      verticalOrigin: VerticalOrigin.BOTTOM,
      pixelOffset: new Cartesian2(0, -36),
      scaleByDistance: new NearFarScalar(1000, 1, 50000, 0.3)
    }
  })
  drawnItems.value.push({ id, name: `热点: ${label}` })
}

function createHotspotIcon(): HTMLCanvasElement {
  const canvas = document.createElement('canvas')
  canvas.width = 32; canvas.height = 32
  const ctx = canvas.getContext('2d')!
  ctx.fillStyle = '#f56c6c'
  ctx.beginPath()
  ctx.arc(16, 12, 10, 0, Math.PI * 2)
  ctx.fill()
  ctx.beginPath()
  ctx.moveTo(16, 32)
  ctx.lineTo(8, 16)
  ctx.lineTo(24, 16)
  ctx.closePath()
  ctx.fill()
  ctx.fillStyle = '#fff'
  ctx.beginPath()
  ctx.arc(16, 12, 4, 0, Math.PI * 2)
  ctx.fill()
  return canvas
}

function removeItem(idx: number) {
  const item = drawnItems.value[idx]
  props.viewer.entities.removeById(item.id)
  drawnItems.value.splice(idx, 1)
}

function stopDraw() {
  drawType.value = ''
  tempPositions.length = 0
  if (handler) { handler.destroy(); handler = null }
}

function clearAll() {
  drawnItems.value.forEach(item => props.viewer.entities.removeById(item.id))
  drawnItems.value = []
  stopDraw()
}

onBeforeUnmount(() => { stopDraw() })
</script>

<style scoped>
.draw-tool { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.drawn-item {
  display: flex; justify-content: space-between; align-items: center;
  padding: 4px 8px; background: rgba(255,255,255,0.05); border-radius: 4px; margin-bottom: 4px;
}
.item-label { font-size: 12px; color: #c0c4cc; }
</style>
