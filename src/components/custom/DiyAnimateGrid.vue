<template>
    <div class="h-full flex items-center justify-center p-4">
        <AnimateGrid :cards>
            <template #logo="{ logo }">
                <img class="logo mx-auto h-10 w-auto" :src="logo" />
            </template>
        </AnimateGrid>
    </div>
</template>
<script lang="ts" setup>
import cloudflare from "../../assets/1.svg";
import AnimateGrid from "../AnimateGrid.vue";

const cards = Array.from({ length: 16 }, () => ({
  logo: cloudflare,
}));
</script>