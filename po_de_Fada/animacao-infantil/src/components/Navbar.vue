<script setup>
import { ref } from 'vue'

const menuAberto = ref(false)

const toggleMenu = () => {
  menuAberto.value = !menuAberto.value
}

const fecharMenu = () => {
  menuAberto.value = false
}
</script>

<template>
  <nav class="navbar-container">
    <div class="navbar-floating">
      
      <!-- LOGOTIPO REDONDO + TEXTO -->
      <a href="#hero" class="nav-logo" @click="fecharMenu">
        <img src="../assets/logo.png" alt="Logotipo Pó de Fada" class="nav-logo-img">
        <span class="nav-brand-text">Pó de Fada</span>
      </a>

      <!-- LINKS DE NAVEGAÇÃO -->
      <div class="nav-menu" :class="{ 'menu-active': menuAberto }">
        <a href="#sobre" class="nav-link" @click="fecharMenu">Sobre</a>
        <a href="#servicos" class="nav-link" @click="fecharMenu">Serviços</a>
        <a href="#duvidas" class="nav-link" @click="fecharMenu">Dúvidas</a>
        <a href="#testemunhos" class="nav-link" @click="fecharMenu">Testemunhos</a>
        <a href="#contacto" class="btn-nav-contactar mobile-only" @click="fecharMenu">Contactar</a>
      </div>

      <!-- BOTÃO CONTACTAR (DESKTOP) + BOTÃO HAMBÚRGUER (MOBILE) -->
      <div class="nav-actions">
        <a href="#contacto" class="btn-nav-contactar desktop-only">Contactar</a>
        
        <!-- BOTÃO HAMBÚRGUER COM ANIMAÇÃO PARA CRUZ -->
        <button 
          class="hamburger-btn" 
          @click="toggleMenu" 
          :class="{ 'is-active': menuAberto }" 
          aria-label="Menu"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>

    </div>
  </nav>
</template>

<style scoped>
/* ─── ESTRUTURA FLUTUANTE ─── */
.navbar-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  padding: 20px 24px 0 24px;
  z-index: 1000;
  pointer-events: none;
}

.navbar-floating {
  max-width: 1200px;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  padding: 12px 32px;
  border-radius: 100px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  box-shadow: 0 10px 30px rgba(153, 126, 189, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.6);
  pointer-events: auto;
}

/* ─── LOGOTIPO ─── */
.nav-logo {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
}

.nav-logo-img {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 0 4px 10px rgba(193, 217, 255, 0.5);
  display: block;
}

.nav-brand-text {
  font-size: 1.25rem;
  font-weight: 800;
  color: #2c3e50;
  letter-spacing: -0.5px;
}

/* ─── LINKS DO MENU ─── */
.nav-menu {
  display: flex;
  align-items: center;
  gap: 32px;
}

.nav-link {
  position: relative;
  text-decoration: none;
  color: #2c3e50;
  font-weight: 600;
  font-size: 1rem;
  padding: 6px 0;
  transition: color 0.3s ease;
}

.nav-link:hover {
  color: #a87fff;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, #c1d9ff, #e8dbff);
  transition: all 0.3s ease;
  transform: translateX(-50%);
  border-radius: 2px;
}

.nav-link:hover::after {
  width: 100%;
}

/* ─── BOTÃO CONTACTAR ─── */
.btn-nav-contactar {
  position: relative;
  display: inline-block;
  background: linear-gradient(135deg, #e8dbff 0%, #c1d9ff 100%);
  color: #2c3e50;
  text-decoration: none;
  padding: 10px 24px;
  border-radius: 50px;
  font-weight: 700;
  font-size: 0.95rem;
  box-shadow: 0 4px 15px rgba(193, 217, 255, 0.4);
  transition: all 0.3s ease;
  overflow: hidden;
}

.btn-nav-contactar::after {
  content: '';
  position: absolute;
  top: 0;
  left: -150%;
  width: 50%;
  height: 100%;
  background: linear-gradient(
    90deg,
    rgba(255, 255, 255, 0) 0%,
    rgba(255, 255, 255, 0.7) 50%,
    rgba(255, 255, 255, 0) 100%
  );
  transform: skewX(-20deg);
}

.btn-nav-contactar:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(193, 217, 255, 0.6);
}

.btn-nav-contactar:hover::after {
  animation: nav-shine 1.2s ease-in-out infinite;
}

@keyframes nav-shine {
  100% { left: 150%; }
}

.mobile-only { display: none; }
.desktop-only { display: inline-block; }

/* ─── BOTÃO HAMBÚRGUER (MOBILE) ─── */
.hamburger-btn {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 5px;
  padding: 6px;
  width: 32px;
  height: 32px;
}

.hamburger-btn span {
  width: 24px;
  height: 2.5px;
  background-color: #2c3e50;
  border-radius: 3px;
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  transform-origin: center;
}

/* ─── TRANSFORMAÇÃO EM CRUZ ('X') ─── */
.hamburger-btn.is-active span:nth-child(1) {
  transform: translateY(7.5px) rotate(45deg);
}

.hamburger-btn.is-active span:nth-child(2) {
  opacity: 0;
  transform: translateX(-10px);
}

.hamburger-btn.is-active span:nth-child(3) {
  transform: translateY(-7.5px) rotate(-45deg);
}

/* ─── RESPONSIVIDADE ─── */
@media (max-width: 768px) {
  .navbar-container {
    padding: 12px 12px 0 12px;
  }
  
  .navbar-floating {
    padding: 10px 20px;
  }

  .desktop-only { display: none; }
  .mobile-only { display: inline-block; margin-top: 10px; }

  .hamburger-btn {
    display: flex;
  }

  .nav-menu {
    position: fixed;
    top: 75px;
    right: 12px;
    width: 220px;
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(16px);
    border-radius: 20px;
    flex-direction: column;
    padding: 24px;
    gap: 18px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.12);
    border: 1px solid rgba(255, 255, 255, 0.8);
    opacity: 0;
    pointer-events: none;
    transform: translateY(-10px);
    transition: all 0.3s ease;
  }

  .nav-menu.menu-active {
    opacity: 1;
    pointer-events: auto;
    transform: translateY(0);
  }
}
</style>