<template>
  <div class="sidebar-root">
    <!-- Hamburger button -->
    <button
      class="hamburger-btn"
      type="button"
      aria-label="Toggle menu"
      v-bind:aria-expanded="isMenuOpen"
      v-on:click="toggleMenu"
    >
      <span class="bar" />
      <span class="bar" />
      <span class="bar" />
    </button>

    <!-- Overlay -->
    <div
      v-if="isMenuOpen"
      class="overlay"
      v-on:click="closeMenu"
    />

    <!-- Sidebar panel -->
    <aside
      class="sidebar"
      v-bind:class="{ open: isMenuOpen }"
      role="navigation"
      aria-label="Main navigation"
    >
      <div class="sidebar-header">
        <h2>Menu</h2>
        <button class="close-btn" type="button" aria-label="Close menu" v-on:click="closeMenu">✕</button>
      </div>

      <nav class="menu-list">
        <a class="menu-item" href="/">🏠 <span>Home</span></a>
        <a class="menu-item" href="/leaderboard">🏆 <span>Leaderboard</span></a>
        <a class="menu-item" href="/calculator">🧮 <span>Calculator</span></a>
        <a class="menu-item" href="/library">📚 <span>Library</span></a>
        <a class="menu-item" href="/settings">⚙️ <span>Settings</span></a>
      </nav>
    </aside>
  </div>
</template>

<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";

const isMenuOpen = ref(false);

const openMenu = () => {
  isMenuOpen.value = true;
};

const closeMenu = () => {
  isMenuOpen.value = false;
};

const toggleMenu = () => {
  isMenuOpen.value ? closeMenu() : openMenu();
};

const onKeyDown = (event: KeyboardEvent) => {
  if (event.key === "Escape" && isMenuOpen.value) {
    closeMenu();
  }
};

onMounted(() => {
  window.addEventListener("keydown", onKeyDown);
});

onBeforeUnmount(() => {
  window.removeEventListener("keydown", onKeyDown);
});
</script>

<style scoped>
.sidebar-root {
  position: fixed;
  top: 16px;
  left: 16px;
  z-index: 1000;
}

/* Hamburger */
.hamburger-btn {
  width: 44px;
  height: 44px;
  border: none;
  border-radius: 10px;
  background: var(--color-tertiary);
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.15);
  cursor: pointer;
  display: inline-flex;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  padding: 10px;
}

.hamburger-btn:hover {
  background: var(--color-quaternary);
}

.bar {
  height: 2px;
  width: 100%;
  border-radius: 999px;
  background: #374151;
}

/* Overlay */
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.45);
  z-index: 1000;
}

/* Sidebar */
.sidebar {
  position: fixed;
  top: 0;
  left: 0;
  height: 100dvh;
  width: 280px;
  background: #111827;
  color: #f9fafb;
  transform: translateX(-100%);
  transition: transform 220ms ease;
  z-index: 1001;
  box-shadow: 6px 0 24px rgba(0, 0, 0, 0.3);
  display: flex;
  flex-direction: column;
}

.sidebar.open {
  transform: translateX(0);
}

.sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 16px 8px 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.12);
}

.sidebar-header h2 {
  margin: 0;
  font-size: 1.1rem;
}

.close-btn {
  border: none;
  background: transparent;
  color: #f9fafb;
  font-size: 1.1rem;
  cursor: pointer;
  width: 32px;
  height: 32px;
  border-radius: 8px;
}

.close-btn:hover {
  background: rgba(255, 255, 255, 0.1);
}

/* Menu */
.menu-list {
  display: flex;
  flex-direction: column;
  padding: 12px;
  gap: 8px;
}

.menu-item {
  text-decoration: none;
  color: inherit;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.04);
  animation: itemIn 220ms ease both;
}

.menu-item:hover {
  background: rgba(255, 255, 255, 0.12);
}

.menu-item:nth-child(1) { animation-delay: 20ms; }
.menu-item:nth-child(2) { animation-delay: 60ms; }
.menu-item:nth-child(3) { animation-delay: 100ms; }
.menu-item:nth-child(4) { animation-delay: 140ms; }
.menu-item:nth-child(5) { animation-delay: 180ms; }

@keyframes itemIn {
  from {
    opacity: 0;
    transform: translateX(-8px) scale(0.98);
  }
  to {
    opacity: 1;
    transform: translateX(0) scale(1);
  }
}
</style>