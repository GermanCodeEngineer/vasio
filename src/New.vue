<script setup lang="ts">
import { useDark, useToggle } from "@vueuse/core";
import ComponentList from "./parts/ComponentList.vue";
import Sidebar from "./parts/Sidebar.vue";

const isDark = useDark();
const toggleDark = useToggle(isDark);
</script>

<template>
    <ComponentList direction="row" gap="20px" expandLast>
        <Sidebar listAs="nav" gap="10px">
            <button>
                <span class="bar" />
                <span class="bar" />
                <span class="bar" />
            </button>

            <a class="menu-item" href="/">🏠 <span>Home</span></a>
            <a class="menu-item" href="/leaderboard">🏆 <span>Leaderboard</span></a>
            <a class="menu-item" href="/calculator">🧮 <span>Calculator</span></a>
            <a class="menu-item" href="/library">📚 <span>Library</span></a>
            <a class="menu-item" href="/settings">⚙️ <span>Settings</span></a>
        </Sidebar>
        <div class="example-image-container">
            <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=800&q=80" alt="Example" class="example-image" />
        </div>
    </ComponentList>
</template>

<style>
.menu-item {
    text-decoration: none;
    color: inherit;
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 10px 12px;
    border-radius: 10px;
    background: var(--mo30);
    animation: itemIn 220ms ease both;
}

.example-image-container {
    width: 100%;
    background-color: lightskyblue;
    display: flex;
    align-items: stretch;
    justify-content: stretch;
    flex: 1;
    min-height: 0;
}
.example-image {
    max-height: 100%;
    max-width: 100%;
}
/* .example-image-container {
    flex: 1;
    min-width: 0;
    display: flex;
    align-items: stretch;
    justify-content: stretch;
} */
</style>

