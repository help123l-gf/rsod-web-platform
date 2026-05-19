<template>
  <div>
    <h2>遥感目标检测</h2>
    <div v-if="compareMode === 'side'" class="side-by-side">
      <div class="image-card">
        <h4>原图</h4>
        <img :src="originalImage" alt="原图" />
      </div>
      <div class="image-card">
        <h4>AI标注结果</h4>
        <img :src="annotatedImage" alt="标注图" />
      </div>
    </div>

    <div v-if="compareMode === 'slider'" class="slider-container">
      <SliderCompare 
        :before="originalImage" 
        :after="annotatedImage" 
      />
    </div>
    
    <button @click="compareMode = compareMode === 'side' ? 'slider' : 'side'" style="margin-top: 20px; padding: 10px;">
      切换对比模式
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
// 注意这里：我把 @/ 改成了 ../，这样系统就能正确找到上一层目录里的组件了
import SliderCompare from '../components/SliderCompare.vue'

const compareMode = ref('slider') // 默认先展示滑块模式
// 目前图片是空的，一会页面上可能会显示裂开的图片图标，这是正常的！
const originalImage = ref('')
const annotatedImage = ref('')
</script>

<style scoped>
/* 稍微加一点样式，让并排模式不至于太丑 */
.side-by-side {
  display: flex;
  justify-content: center;
  gap: 20px;
}
.image-card {
  border: 1px solid #ccc;
  padding: 10px;
}
.slider-container {
  width: 80%;
  margin: 0 auto;
}
</style>