<script setup lang="ts">
import { useDark, useToggle } from "@vueuse/core";
import Sidebar from "./parts/Sidebar.vue";

const isDark = useDark();
const toggleDark = useToggle(isDark);
</script>

<template>
    <Sidebar listAs="nav" gap="10px">
        <a class="menu-item" href="/">🏠 <span>Home</span></a>
        <a class="menu-item" href="/leaderboard">🏆 <span>Leaderboard</span></a>
        <a class="menu-item" href="/calculator">🧮 <span>Calculator</span></a>
        <a class="menu-item" href="/library">📚 <span>Library</span></a>
        <a class="menu-item" href="/settings">⚙️ <span>Settings</span></a>
        <a class="menu-item" href="/">🏠 <span>Home</span></a>
        <a class="menu-item" href="/leaderboard">🏆 <span>Leaderboard</span></a>
        <a class="menu-item" href="/calculator">🧮 <span>Calculator</span></a>
        <a class="menu-item" href="/library">📚 <span>Library</span></a>
        <a class="menu-item" href="/settings">⚙️ <span>Settings</span></a>
        <a class="menu-item" href="/">🏠 <span>Home</span></a>
        <a class="menu-item" href="/leaderboard">🏆 <span>Leaderboard</span></a>
        <a class="menu-item" href="/calculator">🧮 <span>Calculator</span></a>
        <a class="menu-item" href="/library">📚 <span>Library</span></a>
        <a class="menu-item" href="/settings">⚙️ <span>Settings</span></a>
        <a class="menu-item" href="/">🏠 <span>Home</span></a>
        <a class="menu-item" href="/leaderboard">🏆 <span>Leaderboard</span></a>
        <a class="menu-item" href="/calculator">🧮 <span>Calculator</span></a>
        <a class="menu-item" href="/library">📚 <span>Library</span></a>
        <a class="menu-item" href="/settings">⚙️ <span>Settings</span></a>
        <a class="menu-item" href="/">🏠 <span>Home</span></a>
        <a class="menu-item" href="/leaderboard">🏆 <span>Leaderboard</span></a>
        <a class="menu-item" href="/calculator">🧮 <span>Calculator</span></a>
        <a class="menu-item" href="/library">📚 <span>Library</span></a>
        <a class="menu-item" href="/settings">⚙️ <span>Settings</span></a>
        <a class="menu-item" href="/">🏠 <span>Home</span></a>
        <a class="menu-item" href="/leaderboard">🏆 <span>Leaderboard</span></a>
        <a class="menu-item" href="/calculator">🧮 <span>Calculator</span></a>
        <a class="menu-item" href="/library">📚 <span>Library</span></a>
        <a class="menu-item" href="/settings">⚙️ <span>Settings</span></a>
        <a class="menu-item" href="/">🏠 <span>Home</span></a>
        <a class="menu-item" href="/leaderboard">🏆 <span>Leaderboard</span></a>
        <a class="menu-item" href="/calculator">🧮 <span>Calculator</span></a>
        <a class="menu-item" href="/library">📚 <span>Library</span></a>
        <a class="menu-item" href="/settings">⚙️ <span>Settings</span></a>
    </Sidebar>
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
</style>

