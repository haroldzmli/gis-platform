<template>
  <div class="boundary-query">
    <el-form label-position="top" size="small">
      <el-form-item label="区域边线">
        <el-button type="primary" @click="startDrawBoundary" style="width:100%">
          <el-icon><Edit /></el-icon> 绘制区域边线 (右键结束)
        </el-button>
      </el-form-item>

      <el-form-item label="加载GeoJSON边线">
        <el-input v-model="geojsonUrl" placeholder="输入GeoJSON URL" size="small">
          <template #append>
            <el-button @click="loadGeoJSON">加载</el-button>
          </template>
        </el-input>
      </el-form-item>

      <el-form-item label="或粘贴GeoJSON数据">
        <el-input v-model="geojsonText" type="textarea" :rows="4"
          placeholder="粘贴GeoJSON数据..." size="small" />
        <el-button type="primary" @click="parseGeoJSON" style="width:100%;margin-top:8px" size="small">
          解析并加载
        </el-button>
      </el-form-item>

      <el-divider />

      <el-form-item label="数据查询">
        <el-button type="success" @click="startQuery" style="width:100%">
          <el-icon><Search /></el-icon> 点击地图查询数据
        </el-button>
      </el-form-item>

      <el-form-item label="范围查询">
        <el-button type="warning" @click="startRangeQuery" style="width:100%">
          <el-icon><Grid /></el-icon> 绘制矩形范围查询
        </el-button>
      </el-form-item>

      <el-form-item v-if="queryResult">
        <div class="result-box">
          <div class="result-title">查询结果</div>
          <div v-for="(val, key) in queryResult" :key="String(key)" class="info-row">
            <span style="color:#409eff">{{ key }}:</span> {{ val }}
          </div>
        </div>
      </el-form-item>

      <el-form-item v-if="boundaryList.length > 0" label="已加载边线">
        <div v-for="(item, idx) in boundaryList" :key="item.id" class="drawn-item">
          <span class="item-label">{{ item.name }}</span>
          <el-button text type="primary" size="small" @click="flyToBoundary(idx)">
            <el-icon><Position /></el-icon>
          </el-button>
          <el-button text type="danger" size="small" @click="removeBoundary(idx)">
            <el-icon><Delete /></el-icon>
          </el-button>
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
  PolygonHierarchy, Cartesian2, GeoJsonDataSource,
  Rectangle as CesiumRectangle
} from 'cesium'
import type { Viewer } from 'cesium'
import { ElMessage } from 'element-plus'

const props = defineProps<{ viewer: Viewer }>()

const geojsonUrl = ref('')
const geojsonText = ref('')
const queryResult = ref<Record<string, string> | null>(null)
const boundaryList = ref<{ id: string; name: string; positions?: Cartesian3[] }[]>([])

let handler: ScreenSpaceEventHandler | null = null
const entityIds: string[] = []
const dataSourceIds: string[] = []

function startDrawBoundary() {
  stopHandler()
  const pts: Cartesian3[] = []
  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)

  handler.setInputAction((click: { position: Cartesian2 }) => {
    const ray = props.viewer.camera.getPickRay(click.position)
    if (!ray) return
    const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
    if (!cartesian) return
    pts.push(cartesian)
    const id = `boundary_pt_${Date.now()}_${pts.length}`
    props.viewer.entities.add({
      id, position: cartesian,
      point: { pixelSize: 8, color: Color.CYAN, outlineColor: Color.WHITE, outlineWidth: 1 }
    })
    entityIds.push(id)
  }, ScreenSpaceEventType.LEFT_CLICK)

  handler.setInputAction(() => {
    if (pts.length < 2) return
    stopHandler()
    const closed = [...pts, pts[0]]
    const id = `boundary_line_${Date.now()}`
    props.viewer.entities.add({
      id,
      polyline: { positions: closed, width: 3, material: Color.CYAN }
    })
    entityIds.push(id)

    if (pts.length >= 3) {
      const polyId = `boundary_poly_${Date.now()}`
      props.viewer.entities.add({
        id: polyId,
        polygon: {
          hierarchy: new PolygonHierarchy(pts),
          material: Color.CYAN.withAlpha(0.15),
          outline: false
        }
      })
      entityIds.push(polyId)
    }

    boundaryList.value.push({ id, name: `边线 ${boundaryList.value.length + 1}`, positions: pts })
    ElMessage.success('区域边线绘制完成')
  }, ScreenSpaceEventType.RIGHT_CLICK)
}

async function loadGeoJSON() {
  if (!geojsonUrl.value) return
  try {
    const ds = await GeoJsonDataSource.load(geojsonUrl.value, {
      stroke: Color.CYAN,
      fill: Color.CYAN.withAlpha(0.2),
      strokeWidth: 3
    })
    props.viewer.dataSources.add(ds)
    dataSourceIds.push(ds.name)
    props.viewer.flyTo(ds)
    boundaryList.value.push({ id: ds.name, name: `GeoJSON: ${geojsonUrl.value.split('/').pop()}` })
    ElMessage.success('GeoJSON加载成功')
  } catch (e) {
    ElMessage.error('GeoJSON加载失败')
  }
}

async function parseGeoJSON() {
  if (!geojsonText.value) return
  try {
    const data = JSON.parse(geojsonText.value)
    const ds = await GeoJsonDataSource.load(data, {
      stroke: Color.CYAN,
      fill: Color.CYAN.withAlpha(0.2),
      strokeWidth: 3
    })
    props.viewer.dataSources.add(ds)
    dataSourceIds.push(ds.name)
    props.viewer.flyTo(ds)
    boundaryList.value.push({ id: ds.name, name: `GeoJSON数据 ${boundaryList.value.length + 1}` })
    ElMessage.success('GeoJSON解析加载成功')
  } catch (e) {
    ElMessage.error('GeoJSON解析失败，请检查数据格式')
  }
}

function startQuery() {
  stopHandler()
  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)
  handler.setInputAction((click: { position: Cartesian2 }) => {
    const picked = props.viewer.scene.pick(click.position)
    if (picked && picked.id) {
      const entity = picked.id
      queryResult.value = {
        '名称': entity.name || entity.id || '未知',
        '类型': getEntityType(entity),
        'ID': String(entity.id || '')
      }
      if (entity.position) {
        try {
          const pos = entity.position.getValue(props.viewer.clock.currentTime)
          if (pos) {
            const carto = Cartographic.fromCartesian(pos)
            queryResult.value['经度'] = CesiumMath.toDegrees(carto.longitude).toFixed(6) + '°'
            queryResult.value['纬度'] = CesiumMath.toDegrees(carto.latitude).toFixed(6) + '°'
            queryResult.value['高程'] = carto.height.toFixed(1) + 'm'
          }
        } catch (_e) { /* ignore */ }
      }
      if (entity.properties) {
        const names = entity.properties.propertyNames
        for (const n of names) {
          const val = entity.properties[n]
          queryResult.value[n] = val ? String(val.getValue(props.viewer.clock.currentTime)) : ''
        }
      }
    } else {
      const ray = props.viewer.camera.getPickRay(click.position)
      if (ray) {
        const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
        if (cartesian) {
          const carto = Cartographic.fromCartesian(cartesian)
          queryResult.value = {
            '经度': CesiumMath.toDegrees(carto.longitude).toFixed(6) + '°',
            '纬度': CesiumMath.toDegrees(carto.latitude).toFixed(6) + '°',
            '高程': (props.viewer.scene.globe.getHeight(carto) || 0).toFixed(1) + 'm',
            '信息': '未拾取到要素，显示地表信息'
          }
        }
      }
    }
  }, ScreenSpaceEventType.LEFT_CLICK)
}

function startRangeQuery() {
  stopHandler()
  let first: Cartesian3 | null = null
  handler = new ScreenSpaceEventHandler(props.viewer.scene.canvas)

  handler.setInputAction((click: { position: Cartesian2 }) => {
    const ray = props.viewer.camera.getPickRay(click.position)
    if (!ray) return
    const cartesian = props.viewer.scene.globe.pick(ray, props.viewer.scene)
    if (!cartesian) return

    if (!first) {
      first = cartesian
    } else {
      stopHandler()
      const c1 = Cartographic.fromCartesian(first)
      const c2 = Cartographic.fromCartesian(cartesian)
      const west = Math.min(CesiumMath.toDegrees(c1.longitude), CesiumMath.toDegrees(c2.longitude))
      const east = Math.max(CesiumMath.toDegrees(c1.longitude), CesiumMath.toDegrees(c2.longitude))
      const south = Math.min(CesiumMath.toDegrees(c1.latitude), CesiumMath.toDegrees(c2.latitude))
      const north = Math.max(CesiumMath.toDegrees(c1.latitude), CesiumMath.toDegrees(c2.latitude))

      const id = `range_rect_${Date.now()}`
      const corners = Cartesian3.fromDegreesArray([west, south, east, south, east, north, west, north])
      props.viewer.entities.add({
        id,
        polygon: {
          hierarchy: new PolygonHierarchy(corners),
          material: Color.YELLOW.withAlpha(0.15),
          outline: true, outlineColor: Color.YELLOW
        }
      })
      entityIds.push(id)

      const entities = props.viewer.entities.values
      let found = 0
      for (const entity of entities) {
        if (entity.position) {
          try {
            const pos = entity.position.getValue(props.viewer.clock.currentTime)
            if (pos) {
              const ec = Cartographic.fromCartesian(pos)
              const lng = CesiumMath.toDegrees(ec.longitude)
              const lat = CesiumMath.toDegrees(ec.latitude)
              if (lng >= west && lng <= east && lat >= south && lat <= north) found++
            }
          } catch (_e) { /* ignore */ }
        }
      }

      queryResult.value = {
        '查询范围': `${west.toFixed(4)}°~${east.toFixed(4)}°, ${south.toFixed(4)}°~${north.toFixed(4)}°`,
        '范围内要素数': String(found),
        '面积': ((east - west) * (north - south) * 111320 * 111320 * Math.cos(((south + north) / 2) * Math.PI / 180)).toFixed(0) + ' m²'
      }
    }
  }, ScreenSpaceEventType.LEFT_CLICK)
}

function getEntityType(entity: any): string {
  if (entity.point) return '点'
  if (entity.polyline) return '线'
  if (entity.polygon) return '面'
  if (entity.billboard) return '标注'
  if (entity.ellipse) return '椭圆'
  if (entity.rectangle) return '矩形'
  return '未知'
}

function flyToBoundary(idx: number) {
  const item = boundaryList.value[idx]
  if (item.positions && item.positions.length > 0) {
    props.viewer.camera.flyTo({
      destination: item.positions[0],
      duration: 1.5
    })
  }
}

function removeBoundary(idx: number) {
  const item = boundaryList.value[idx]
  props.viewer.entities.removeById(item.id)
  boundaryList.value.splice(idx, 1)
}

function stopHandler() {
  if (handler) { handler.destroy(); handler = null }
}

function clearAll() {
  entityIds.forEach(id => props.viewer.entities.removeById(id))
  entityIds.length = 0
  boundaryList.value = []
  queryResult.value = null
  stopHandler()
  for (let i = props.viewer.dataSources.length - 1; i >= 0; i--) {
    props.viewer.dataSources.remove(props.viewer.dataSources.get(i))
  }
}

onBeforeUnmount(() => { clearAll() })
</script>

<style scoped>
.boundary-query { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.result-box { background: rgba(0,0,0,0.3); border-radius: 6px; padding: 10px; width: 100%; }
.result-title { color: #409eff; font-size: 12px; margin-bottom: 6px; }
.info-row { color: #e0e0e0; font-size: 13px; margin: 3px 0; }
.drawn-item {
  display: flex; justify-content: space-between; align-items: center;
  padding: 4px 8px; background: rgba(255,255,255,0.05); border-radius: 4px; margin-bottom: 4px;
}
.item-label { font-size: 12px; color: #c0c4cc; flex: 1; }
</style>