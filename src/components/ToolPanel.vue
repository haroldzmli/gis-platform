<template>
  <div class="tool-panel" :class="{ expanded: isExpanded }">
    <div class="panel-header">
      <span class="panel-title">{{ panelTitle }}</span>
      <div>
        <el-button text @click="isExpanded = !isExpanded" size="small">
          <el-icon><Minus v-if="isExpanded" /><FullScreen v-else /></el-icon>
        </el-button>
        <el-button text @click="$emit('close')" size="small">
          <el-icon><Close /></el-icon>
        </el-button>
      </div>
    </div>
    <div class="panel-body" v-show="isExpanded">
      <SceneControl v-if="activeTool === 'scene'" :viewer="viewer" />
      <MeasureTool v-else-if="activeTool === 'measure'" :viewer="viewer" />
      <CompareTool v-else-if="activeTool === 'compare'" :viewer="viewer" />
      <DrawTool v-else-if="activeTool === 'draw'" :viewer="viewer" />
      <BufferAnalysis v-else-if="activeTool === 'buffer'" :viewer="viewer" />
      <SunAnalysis v-else-if="activeTool === 'sun'" :viewer="viewer" />
      <FloodAnalysis v-else-if="activeTool === 'flood'" :viewer="viewer" />
      <ViewshedAnalysis v-else-if="activeTool === 'viewshed'" :viewer="viewer" />
      <CutFillAnalysis v-else-if="activeTool === 'cutfill'" :viewer="viewer" />
      <ContourAnalysis v-else-if="activeTool === 'contour'" :viewer="viewer" />
      <BoundaryQuery v-else-if="activeTool === 'boundary'" :viewer="viewer" />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import type { Viewer } from 'cesium'
import SceneControl from './SceneControl.vue'
import MeasureTool from './MeasureTool.vue'
import CompareTool from './CompareTool.vue'
import DrawTool from './DrawTool.vue'
import BufferAnalysis from './BufferAnalysis.vue'
import SunAnalysis from './SunAnalysis.vue'
import FloodAnalysis from './FloodAnalysis.vue'
import ViewshedAnalysis from './ViewshedAnalysis.vue'
import CutFillAnalysis from './CutFillAnalysis.vue'
import ContourAnalysis from './ContourAnalysis.vue'
import BoundaryQuery from './BoundaryQuery.vue'

const props = defineProps<{
  activeTool: string
  viewer: Viewer
}>()

defineEmits(['close'])

const isExpanded = ref(true)

const titleMap: Record<string, string> = {
  scene: '场景控制',
  measure: '测量与剖切',
  compare: '卷帘对比分析',
  draw: '标绘绘制',
  buffer: '缓冲与叠加分析',
  sun: '日照与阴影分析',
  flood: '淹没分析',
  viewshed: '视域分析',
  cutfill: '填挖方分析',
  contour: '高程轮廓分析',
  boundary: '边线与数据查询'
}

const panelTitle = computed(() => titleMap[props.activeTool] || '工具')
</script>

<style scoped>
.tool-panel {
  position: absolute;
  top: 10px;
  left: 10px;
  width: 340px;
  max-height: calc(100% - 50px);
  background: rgba(20, 25, 35, 0.92);
  border-radius: 8px;
  border: 1px solid rgba(64, 158, 255, 0.3);
  z-index: 200;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
}
.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 14px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  cursor: move;
}
.panel-title {
  color: #409eff;
  font-size: 14px;
  font-weight: 600;
}
.panel-body {
  padding: 12px;
  overflow-y: auto;
  max-height: calc(100vh - 150px);
  color: #e0e0e0;
}
.panel-body :deep(.el-form-item__label) {
  color: #c0c4cc;
}
.panel-body :deep(.el-input__inner) {
  color: #e0e0e0;
}
.panel-body :deep(.el-button) {
  font-size: 12px;
}
.panel-header .el-button {
  color: #aaa;
}
.panel-header .el-button:hover {
  color: #409eff;
}
</style>
