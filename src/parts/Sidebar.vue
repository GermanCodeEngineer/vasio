<script setup lang="ts">
import ComponentList from "./ComponentList.vue";
const props = withDefaults(defineProps<{
    listAs?: string,
    gap: string,
}>(), {
    listAs: 'div',
});
</script>

<template>
    <ComponentList class="sidebar-root" :gap="props.gap" direction="column" :as="props.listAs">
        <slot />
    </ComponentList>
</template>

<style>
.sidebar-root {
    background: var(--mo10);

    width: min(30vw, 200px);
    min-height: 100vh;

    padding-left: 10px;
    padding-right: 10px;
    padding-top: 10px;
    padding-bottom: 10px;
}
</style>