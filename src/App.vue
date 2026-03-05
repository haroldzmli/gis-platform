<template>
  <div class="app-container">
    <el-container class="full-height">
      <el-aside :width="sidebarCollapsed ? '64px' : '240px'" class="sidebar">
        <div class="logo-area">
          <el-icon :size="28" color="#409eff"><MapLocation /></el-icon>
          <span v-if="!sidebarCollapsed" class="logo-text">三维GIS平台</span>
        </div>
        <el-menu
          :default-active="activeMenu"
          :collapse="sidebarCollapsed"
          background-color="#1d1e1f"
          text-color="#bfcbd9"
          active-text-color="#409eff"
          @select="handleMenuSelect"
        >
          <el-menu-item index="scene">
            <el-icon><View /></el-icon>
            <template #title>场景控制</template>
          </el-menu-item>
          <el-menu-item index="measure">
            <el-icon><Ruler /></el-icon>
            <template #title>测量与剖切</template>
          </el-menu-item>
          <el-menu-item index="compare">
            <el-icon><Switch /></el-icon>
            <template #title>卷帘对比</template>
          </el-menu-item>
          <el-menu-item index="draw">
            <el-icon><Edit /></el-icon>
            <template #title>标绘绘制</template>
          </el-menu-item>
          <el-menu-item index="buffer">
            <el-icon><CirclePlus /></el-icon>
            <template #title>缓冲叠加分析</template>
          </el-menu-item>
          <el-menu-item index="sun">
            <el-icon><Sunny /></el-icon>
            <template #title>日照阴影分析</template>
          </el-menu-item>
          <el-menu-item index="flood">
            <el-icon><Ship /></el-icon>
            <template #title>淹没分析</template>
          </el-menu-item>
          <el-menu-item index="viewshed">
            <el-icon><Aim /></el-icon>
            <template #title>视域分析</template>
          </el-menu-item>
          <el-menu-item index="cutfill">
            <el-icon><Histogram /></el-icon>
            <template #title>填挖方分析</template>
          </el-menu-item>
          <el-menu-item index="contour">
            <el-icon><TrendCharts /></el-icon>
            <template #title>高程轮廓分析</template>
          </el-menu-item>
          <el-menu-item index="boundary">
            <el-icon><Place /></el-icon>
            <template #title>边线与查询</template>
          </el-menu-item>
        </el-menu>
        <div class="collapse-btn" @click="sidebarCollapsed = !sidebarCollapsed">
          <el-icon v-if="sidebarCollapsed"><DArrowRight /></el-icon>
          <el-icon v-else><DArrowLeft /></el-icon>
        </div>
      </el-aside>
      <el-main class="main-area">
        <div class="cesium-wrapper" ref="cesiumContainer">
          <div id="cesiumContainer" class="cesium-viewer"></div>
          <ToolPanel
            v-if="activeMenu && viewer"
            :active-tool="activeMenu"
            :viewer="viewer"
            @close="activeMenu = ''"
          />
          <div class="top-toolbar">
            <el-button-group>
              <el-tooltip content="截图" placement="bottom">
                <el-button @click="takeScreenshot" :icon="Camera" circle />
              </el-tooltip>
              <el-tooltip content="复位" placement="bottom">
                <el-button @click="resetView" :icon="RefreshRight" circle />
              </el-tooltip>
              <el-tooltip content="2D视图" placement="bottom">
                <el-button @click="setSceneMode(1)" circle>2D</el-button>
              </el-tooltip>
              <el-tooltip content="3D视图" placement="bottom">
                <el-button @click="setSceneMode(3)" circle>3D</el-button>
              </el-tooltip>
              <el-tooltip content="2.5D视图" placement="bottom">
                <el-button @click="setSceneMode(2)" circle>CV</el-button>
              </el-tooltip>
            </el-button-group>
          </div>
          <div class="bottom-info">
            <span v-if="mousePosition">
              经度: {{ mousePosition.lng.toFixed(6) }}° |
              纬度: {{ mousePosition.lat.toFixed(6) }}° |
              高程: {{ mousePosition.height.toFixed(1) }}m
            </span>
            <span v-if="cameraInfo">
              | 相机高度: {{ cameraInfo.height.toFixed(0) }}m
            </span>
          </div>
        </div>
      </el-main>
    </el-container>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount, shallowRef } from 'vue'
import {
  Viewer,
  Cartesian3,
  Math as CesiumMath,
  SceneMode,
  Cartographic,
  Ellipsoid,
  ScreenSpaceEventHandler,
  ScreenSpaceEventType,
  defined,
  Ion,
  ImageryLayer
} from 'cesium'
import { Camera, RefreshRight } from '@element-plus/icons-vue'
import { saveAs } from 'file-saver'
import ToolPanel from './components/ToolPanel.vue'

const cesiumContainer = ref<HTMLDivElement>()
const viewer = shallowRef<Viewer>()
const sidebarCollapsed = ref(false)
const activeMenu = ref('')
const mousePosition = ref<{ lng: number; lat: number; height: number } | null>(null)
const cameraInfo = ref<{ height: number } | null>(null)
let handler: ScreenSpaceEventHandler | null = null

Ion.defaultAccessToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiI0YjA0ZjVhNi0yMjk3LTQwMjktYjQ5MC0xZTI0NTdkNGIzNmIiLCJpZCI6MjU5LCJpYXQiOjE3MjU0MTc2Mjh9.default'

onMounted(() => {
  const v = new Viewer('cesiumContainer', {
    animation: false,
    baseLayerPicker: true,
    fullscreenButton: false,
    vrButton: false,
    geocoder: true,
    homeButton: false,
    infoBox: true,
    sceneModePicker: false,
    selectionIndicator: true,
    timeline: false,
    navigationHelpButton: false,
    shouldAnimate: true,
    terrainProvider: undefined
  })

  v.scene.globe.enableLighting = true
  v.scene.globe.depthTestAgainstTerrain = true

  v.camera.flyTo({
    destination: Cartesian3.fromDegrees(116.4, 39.9, 15000000),
    duration: 0
  })

  viewer.value = v

  handler = new ScreenSpaceEventHandler(v.scene.canvas)
  handler.setInputAction((movement: any) => {
    const cartesian = v.camera.pickEllipsoid(
      movement.endPosition,
      v.scene.globe.ellipsoid
    )
    if (cartesian) {
      const cartographic = Cartographic.fromCartesian(cartesian)
      mousePosition.value = {
        lng: CesiumMath.toDegrees(cartographic.longitude),
        lat: CesiumMath.toDegrees(cartographic.latitude),
        height: cartographic.height
      }
    }
    cameraInfo.value = {
      height: v.camera.positionCartographic.height
    }
  }, ScreenSpaceEventType.MOUSE_MOVE)
})

onBeforeUnmount(() => {
  handler?.destroy()
  viewer.value?.destroy()
})

function handleMenuSelect(index: string) {
  activeMenu.value = activeMenu.value === index ? '' : index
}

function takeScreenshot() {
  const v = viewer.value
  if (!v) return
  v.render()
  const canvas = v.scene.canvas
  canvas.toBlob((blob: Blob | null) => {
    if (blob) {
      saveAs(blob, `screenshot_${Date.now()}.png`)
    }
  })
}

function resetView() {
  viewer.value?.camera.flyTo({
    destination: Cartesian3.fromDegrees(116.4, 39.9, 15000000),
    duration: 1.5
  })
}

function setSceneMode(mode: number) {
  const v = viewer.value
  if (!v) return
  if (mode === 1) v.scene.mode = SceneMode.SCENE2D
  else if (mode === 2) v.scene.mode = SceneMode.COLUMBUS_VIEW
  else v.scene.mode = SceneMode.SCENE3D
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
html, body, #app {
  width: 100%;
  height: 100%;
  overflow: hidden;
  font-family: 'Microsoft YaHei', sans-serif;
}
.app-container {
  width: 100%;
  height: 100%;
}
.full-height {
  height: 100%;
}
.sidebar {
  background: #1d1e1f;
  transition: width 0.3s;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border-right: 1px solid #333;
}
.logo-area {
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border-bottom: 1px solid #333;
}
.logo-text {
  font-size: 16px;
  font-weight: bold;
  color: #409eff;
  white-space: nowrap;
}
.el-menu {
  border-right: none !important;
  flex: 1;
  overflow-y: auto;
}
.collapse-btn {
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  color: #bfcbd9;
  border-top: 1px solid #333;
}
.collapse-btn:hover {
  background: #263445;
}
.main-area {
  padding: 0 !important;
  position: relative;
}
.cesium-wrapper {
  width: 100%;
  height: 100%;
  position: relative;
}
.cesium-viewer {
  width: 100%;
  height: 100%;
}
.top-toolbar {
  position: absolute;
  top: 10px;
  right: 10px;
  z-index: 100;
}
.top-toolbar .el-button {
  background: rgba(0, 0, 0, 0.6);
  border-color: #555;
  color: #fff;
}
.top-toolbar .el-button:hover {
  background: rgba(64, 158, 255, 0.8);
  border-color: #409eff;
}
.bottom-info {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 30px;
  background: rgba(0, 0, 0, 0.7);
  color: #fff;
  font-size: 12px;
  display: flex;
  align-items: center;
  padding: 0 16px;
  z-index: 100;
}
.cesium-viewer .cesium-widget-credits {
  display: none !important;
}
</style>
