<script setup lang="ts">
const props = withDefaults(defineProps<{
    as?: string,
    direction: 'row' | 'column',
    gap: string,
    expandLast?: boolean,
}>(), {
    as: 'div',
    expandLast: false,
});
</script>

<template>
    <component
        :is="props.as"
        :style="{ display: 'flex', flexDirection: props.direction, gap: props.gap }"
        :class="{ 'expand-last': props.expandLast }"
    >
        <slot />
    </component>
</template>
<style scoped>
/* .expand-last > :last-child {
    flex: 1 1 0%;
    min-width: 0;
    min-height: 0;
} */
</style>
