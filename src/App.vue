<script setup lang="ts">
import { ref } from "vue";
import DiyInteractiveGridPattern from "./components/DiyInteractiveGridPattern.vue";
import DiyTailedCursor from "./components/DiyTailedCursor.vue";
import NeuralBg from "./components/NeuralBg.vue";
import RippleButton from "./components/RippleButton.vue";
import DiyAnimateGrid from "./components/custom/DiyAnimateGrid.vue";

// 当前显示的组件 key
const current = ref<"neural" | "bubbles" | "tailedCursor" | "animate_grid">("neural");

// 组件映射表
const components = {
  neural: NeuralBg,
  bubbles: DiyInteractiveGridPattern,
  tailedCursor:DiyTailedCursor,
  animate_grid:DiyAnimateGrid
};
</script>

<template>
  <div class="relative w-full h-screen bg-black">
    <!-- 切换按钮固定在中下方 -->
    <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 flex gap-4 z-50">
      <RippleButton @click="current = 'neural'">NeuralBg</RippleButton>
      <RippleButton @click="current = 'bubbles'">BubblesBg</RippleButton>
      <RippleButton @click="current = 'tailedCursor'">tailedCursor</RippleButton>
      <RippleButton @click="current = 'animate_grid'">Animate Grid</RippleButton>
    </div>

    <!-- 动态组件 -->
    <div class="w-full h-full">
      <component :is="components[current]" />
    </div>
  </div>
</template>
