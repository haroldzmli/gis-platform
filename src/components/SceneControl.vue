<template>
  <div class="scene-control">
    <el-form label-position="top" size="small">
      <el-form-item label="快速定位">
        <el-select v-model="selectedCity" placeholder="选择城市" @change="flyToCity" style="width:100%">
          <el-option v-for="c in cities" :key="c.name" :label="c.name" :value="c.name" />
        </el-select>
      </el-form-item>
      <el-form-item label="自定义定位">
        <el-row :gutter="8">
          <el-col :span="8">
            <el-input v-model.number="customLng" placeholder="经度" size="small" />
          </el-col>
          <el-col :span="8">
            <el-input v-model.number="customLat" placeholder="纬度" size="small" />
          </el-col>
          <el-col :span="8">
            <el-input v-model.number="customAlt" placeholder="高度(m)" size="small" />
          </el-col>
        </el-row>
        <el-button type="primary" size="small" @click="flyToCustom" style="margin-top:8px;width:100%">
          飞行定位
        </el-button>
      </el-form-item>
      <el-divider />
      <el-form-item label="场景设置">
        <el-checkbox v-model="enableLighting" @change="toggleLighting">光照效果</el-checkbox>
        <el-checkbox v-model="depthTest" @change="toggleDepthTest">深度检测</el-checkbox>
        <el-checkbox v-model="showAtmosphere" @change="toggleAtmosphere">大气效果</el-checkbox>
        <el-checkbox v-model="enableFog" @change="toggleFog">雾效</el-checkbox>
      </el-form-item>
      <el-divider />
      <el-form-item label="地形夸张">
        <el-slider v-model="terrainExaggeration" :min="1" :max="10" :step="0.5"
          show-stops @change="setTerrainExaggeration" />
      </el-form-item>
      <el-divider />
      <el-form-item label="截图">
        <el-button type="success" @click="takeScreenshot" style="width:100%">
          <el-icon><Camera /></el-icon> 截取当前视图
        </el-button>
      </el-form-item>
    </el-form>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { Cartesian3, Math as CesiumMath } from 'cesium'
import type { Viewer } from 'cesium'
import { saveAs } from 'file-saver'

const props = defineProps<{ viewer: Viewer }>()

const cities = [
  { name: '北京', lng: 116.4, lat: 39.9, alt: 50000 },
  { name: '上海', lng: 121.47, lat: 31.23, alt: 50000 },
  { name: '广州', lng: 113.26, lat: 23.13, alt: 50000 },
  { name: '深圳', lng: 114.07, lat: 22.55, alt: 30000 },
  { name: '成都', lng: 104.07, lat: 30.67, alt: 50000 },
  { name: '重庆', lng: 106.55, lat: 29.56, alt: 50000 },
  { name: '杭州', lng: 120.15, lat: 30.28, alt: 50000 },
  { name: '武汉', lng: 114.3, lat: 30.6, alt: 50000 },
  { name: '西安', lng: 108.94, lat: 34.26, alt: 50000 },
  { name: '拉萨', lng: 91.17, lat: 29.65, alt: 80000 }
]

const selectedCity = ref('')
const customLng = ref(116.4)
const customLat = ref(39.9)
const customAlt = ref(50000)
const enableLighting = ref(true)
const depthTest = ref(true)
const showAtmosphere = ref(true)
const enableFog = ref(true)
const terrainExaggeration = ref(1)

function flyToCity(name: string) {
  const city = cities.find(c => c.name === name)
  if (city) {
    props.viewer.camera.flyTo({
      destination: Cartesian3.fromDegrees(city.lng, city.lat, city.alt),
      duration: 2
    })
  }
}

function flyToCustom() {
  props.viewer.camera.flyTo({
    destination: Cartesian3.fromDegrees(customLng.value, customLat.value, customAlt.value),
    duration: 2
  })
}

function toggleLighting(val: boolean | string | number) {
  props.viewer.scene.globe.enableLighting = val as boolean
}

function toggleDepthTest(val: boolean | string | number) {
  props.viewer.scene.globe.depthTestAgainstTerrain = val as boolean
}

function toggleAtmosphere(val: boolean | string | number) {
  if (props.viewer.scene.skyAtmosphere) props.viewer.scene.skyAtmosphere.show = val as boolean
}

function toggleFog(val: boolean | string | number) {
  props.viewer.scene.fog.enabled = val as boolean
}

function setTerrainExaggeration(val: number) {
  props.viewer.scene.verticalExaggeration = val
}

function takeScreenshot() {
  props.viewer.render()
  const canvas = props.viewer.scene.canvas
  canvas.toBlob((blob: Blob | null) => {
    if (blob) saveAs(blob, `screenshot_${Date.now()}.png`)
  })
}
</script>

<style scoped>
.scene-control { font-size: 13px; }
.el-divider { margin: 10px 0; border-color: rgba(255,255,255,0.1); }
.el-checkbox { color: #c0c4cc; display: block; margin: 4px 0; }
</style>
