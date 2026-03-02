<script setup lang="ts">
const props = withDefaults(defineProps<{
    as?: string,
    direction: 'row' | 'column',
    gap: string,
}>(), {
    as: 'div',
});
</script>

<template>
    <component :is="props.as" :style="{ display: 'flex', flexDirection: props.direction, gap: props.gap }">
        <slot />
    </component>
</template>
