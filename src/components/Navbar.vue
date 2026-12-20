
<script setup>
import { ref } from 'vue'

// Controla si el menú móvil está abierto o cerrado
const menuOpen = ref(false)
</script>

<template>
  <header class="navbar">

    <!-- Logo personal -->
    <a href="#home" class="logo">
      LC<span>.</span>
    </a>

    <!-- Botón para abrir el menú móvil -->
    <button
      class="menu-toggle"
      @click="menuOpen = !menuOpen"
      :aria-expanded="menuOpen"
      aria-label="Abrir o cerrar menú"
    >
      ☰
    </button>

    <!-- Enlaces de navegación -->
    <nav
      class="nav-links"
      :class="{ 'nav-open': menuOpen }"
    >
      <a href="#home" @click="menuOpen = false">
        Home
      </a>

      <a href="#about" @click="menuOpen = false">
        About
      </a>

      <a href="#skills" @click="menuOpen = false">
        Skills
      </a>

      <a href="#projects" @click="menuOpen = false">
        Projects
      </a>

      <a href="#contact" @click="menuOpen = false">
        Contact
      </a>
    </nav>

    <!-- Selector de idioma (visual por ahora) -->
    <button class="language-button">
      ES / EN
    </button>

  </header>
</template>
