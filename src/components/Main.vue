<script setup lang="ts">
import Header from '@/components/general/Title.vue';
</script>
<template>
    <div class="w-full h-full flex flex-col">
        <Header></Header>
        <router-view v-slot="{ Component }" class="flex-1">
            <transition
            name="page"
            mode="out-in"
            >
            <component :is="Component" />
            </transition>
        </router-view>
    </div>
</template>

<style>

</style>