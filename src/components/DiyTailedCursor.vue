<script setup lang="ts">
import TailedCursor from './TailedCursor.vue';

</script>

<template>
    <div class="relative h-full w-full rounded-xl overflow-clip flex flex-col items-center justify-center gap-4">
        <span class="absolute opacity-50 text-3xl"> Hover here </span>
        <TailedCursor :base-thickness="30" :colors="['#ffffff']" :speed-multiplier="0.5" :max-age="500"
            :enable-fade="false" :enable-shader-effect="false" />
    </div>
</template>