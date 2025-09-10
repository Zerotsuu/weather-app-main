<script setup lang="ts">
import LogoIcon from '@/assets/images/logo.svg'
import DropDownMenu from '@/components/ui/DropDownMenu.vue';
</script>


<template>
    <nav class="flex justify-between bg-neutral-900  max-h-20 w-full items-center">
        <!-- Left: Logo -->
        <div class="flex items-center">
            <img :src="LogoIcon" alt="Logo" class="h-auto w-48" />
        </div>
        <!-- Right: Action (e.g., button) -->
        <DropDownMenu />




    </nav>
</template>