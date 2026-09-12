<template>
  <div class="sparkles-global-wrapper">
    <!-- MARGEM ESQUERDA (23 Estrelas) -->
    <div class="sparkle sparkle-gold sp-1"></div>
    <div class="sparkle sparkle-lilac sp-2"></div>
    <div class="sparkle sparkle-pink sp-3"></div>
    <div class="sparkle sparkle-gold sp-4"></div>
    <div class="sparkle sparkle-lilac sp-5"></div>
    <div class="sparkle sparkle-pink sp-6"></div>
    <div class="sparkle sparkle-gold sp-7"></div>
    <div class="sparkle sparkle-lilac sp-8"></div>
    <div class="sparkle sparkle-pink sp-9"></div>
    <div class="sparkle sparkle-gold sp-10"></div>
    <div class="sparkle sparkle-lilac sp-11"></div>
    <div class="sparkle sparkle-pink sp-12"></div>
    <div class="sparkle sparkle-gold sp-13"></div>
    <div class="sparkle sparkle-lilac sp-14"></div>
    <div class="sparkle sparkle-pink sp-15"></div>
    <div class="sparkle sparkle-gold sp-16"></div>
    <div class="sparkle sparkle-lilac sp-17"></div>
    <div class="sparkle sparkle-pink sp-18"></div>
    <div class="sparkle sparkle-gold sp-19"></div>
    <div class="sparkle sparkle-lilac sp-20"></div>
    <div class="sparkle sparkle-pink sp-21"></div>
    <div class="sparkle sparkle-gold sp-22"></div>
    <div class="sparkle sparkle-lilac sp-23"></div>

    <!-- MARGEM DIREITA (22 Estrelas) -->
    <div class="sparkle sparkle-pink sp-24"></div>
    <div class="sparkle sparkle-gold sp-25"></div>
    <div class="sparkle sparkle-lilac sp-26"></div>
    <div class="sparkle sparkle-pink sp-27"></div>
    <div class="sparkle sparkle-gold sp-28"></div>
    <div class="sparkle sparkle-lilac sp-29"></div>
    <div class="sparkle sparkle-pink sp-30"></div>
    <div class="sparkle sparkle-gold sp-31"></div>
    <div class="sparkle sparkle-lilac sp-32"></div>
    <div class="sparkle sparkle-pink sp-33"></div>
    <div class="sparkle sparkle-gold sp-34"></div>
    <div class="sparkle sparkle-lilac sp-35"></div>
    <div class="sparkle sparkle-pink sp-36"></div>
    <div class="sparkle sparkle-gold sp-37"></div>
    <div class="sparkle sparkle-lilac sp-38"></div>
    <div class="sparkle sparkle-pink sp-39"></div>
    <div class="sparkle sparkle-gold sp-40"></div>
    <div class="sparkle sparkle-lilac sp-41"></div>
    <div class="sparkle sparkle-pink sp-42"></div>
    <div class="sparkle sparkle-gold sp-43"></div>
    <div class="sparkle sparkle-lilac sp-44"></div>
    <div class="sparkle sparkle-pink sp-45"></div>
  </div>
</template>

<style scoped>
.sparkles-global-wrapper {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  pointer-events: none;
  z-index: 10;
  overflow: hidden;
}

.sparkle {
  position: absolute;
  clip-path: polygon(50% 0%, 61% 35%, 100% 50%, 61% 65%, 50% 100%, 39% 65%, 0% 50%, 39% 35%);
  animation: pulse-twinkle 3.5s ease-in-out infinite;
}

.sparkle-gold { background: #ffcc00; filter: drop-shadow(0 0 6px rgba(255, 204, 0, 0.9)) drop-shadow(0 0 12px rgba(168, 127, 255, 0.4)); }
.sparkle-lilac { background: #a87fff; filter: drop-shadow(0 0 6px rgba(168, 127, 255, 0.9)) drop-shadow(0 0 12px rgba(168, 127, 255, 0.6)); }
.sparkle-pink { background: #ff99cc; filter: drop-shadow(0 0 6px rgba(255, 153, 204, 0.9)) drop-shadow(0 0 12px rgba(255, 153, 204, 0.5)); }

@keyframes pulse-twinkle {
  0%, 100% { transform: scale(0.6) rotate(0deg); opacity: 0.3; }
  50% { transform: scale(1.3) rotate(90deg); opacity: 1; }
}

/* ─── MARGEM ESQUERDA (Totalmente encostadas ao limite esquerdo: de 2% a 12%) ─── */
.sp-1 { top: 2%; left: 3%; width: 16px; height: 16px; animation-delay: 0s; }
.sp-2 { top: 6%; left: 8%; width: 12px; height: 12px; animation-delay: 1.2s; }
.sp-3 { top: 11%; left: 4%; width: 10px; height: 10px; animation-delay: 0.5s; }
.sp-4 { top: 16%; left: 11%; width: 20px; height: 20px; animation-delay: 2.1s; }
.sp-5 { top: 21%; left: 2%; width: 15px; height: 15px; animation-delay: 0.8s; }
.sp-6 { top: 25%; left: 9%; width: 9px; height: 9px; animation-delay: 2.5s; }
.sp-7 { top: 29%; left: 5%; width: 18px; height: 18px; animation-delay: 1.7s; }
.sp-8 { top: 34%; left: 12%; width: 14px; height: 14px; animation-delay: 0.3s; }
.sp-9 { top: 38%; left: 4%; width: 16px; height: 16px; animation-delay: 1.5s; }
.sp-10 { top: 43%; left: 10%; width: 11px; height: 11px; animation-delay: 0.2s; }
.sp-11 { top: 47%; left: 3%; width: 14px; height: 14px; animation-delay: 2.8s; }
.sp-12 { top: 52%; left: 8%; width: 19px; height: 19px; animation-delay: 1.1s; }
.sp-13 { top: 56%; left: 5%; width: 13px; height: 13px; animation-delay: 0.9s; }
.sp-14 { top: 61%; left: 11%; width: 10px; height: 10px; animation-delay: 2.3s; }
.sp-15 { top: 65%; left: 4%; width: 17px; height: 17px; animation-delay: 0.6s; }
.sp-16 { top: 69%; left: 9%; width: 15px; height: 15px; animation-delay: 1.4s; }
.sp-17 { top: 74%; left: 2%; width: 12px; height: 12px; animation-delay: 0.1s; }
.sp-18 { top: 78%; left: 12%; width: 22px; height: 22px; animation-delay: 2.7s; }
.sp-19 { top: 83%; left: 6%; width: 9px; height: 9px; animation-delay: 1.8s; }
.sp-20 { top: 87%; left: 10%; width: 14px; height: 14px; animation-delay: 0.4s; }
.sp-21 { top: 92%; left: 3%; width: 18px; height: 18px; animation-delay: 2.2s; }
.sp-22 { top: 96%; left: 8%; width: 12px; height: 12px; animation-delay: 0.7s; }
.sp-23 { top: 99%; left: 5%; width: 16px; height: 16px; animation-delay: 1.3s; }

/* ─── MARGEM DIREITA (Totalmente encostadas ao limite direito: de 2% a 12%) ─── */
.sp-24 { top: 3%; right: 5%; width: 14px; height: 14px; animation-delay: 2.2s; }
.sp-25 { top: 7%; right: 9%; width: 18px; height: 18px; animation-delay: 1.0s; }
.sp-26 { top: 12%; right: 4%; width: 20px; height: 20px; animation-delay: 0.7s; }
.sp-27 { top: 17%; right: 11%; width: 11px; height: 11px; animation-delay: 1.9s; }
.sp-28 { top: 22%; right: 3%; width: 15px; height: 15px; animation-delay: 2.6s; }
.sp-29 { top: 26%; right: 8%; width: 16px; height: 16px; animation-delay: 0.3s; }
.sp-30 { top: 31%; right: 12%; width: 10px; height: 10px; animation-delay: 1.3s; }
.sp-31 { top: 35%; right: 6%; width: 17px; height: 17px; animation-delay: 2.4s; }
.sp-32 { top: 40%; right: 10%; width: 12px; height: 12px; animation-delay: 0.8s; }
.sp-33 { top: 44%; right: 2%; width: 9px; height: 9px; animation-delay: 1.6s; }
.sp-34 { top: 49%; right: 7%; width: 10px; height: 10px; animation-delay: 1.1s; }
.sp-35 { top: 54%; right: 12%; width: 13px; height: 13px; animation-delay: 2.9s; }
.sp-36 { top: 58%; right: 4%; width: 9px; height: 9px; animation-delay: 0.6s; }
.sp-37 { top: 63%; right: 9%; width: 18px; height: 18px; animation-delay: 1.8s; }
.sp-38 { top: 67%; right: 3%; width: 14px; height: 14px; animation-delay: 0.2s; }
.sp-39 { top: 72%; right: 11%; width: 11px; height: 11px; animation-delay: 2.5s; }
.sp-40 { top: 76%; right: 5%; width: 15px; height: 15px; animation-delay: 1.4s; }
.sp-41 { top: 81%; right: 8%; width: 12px; height: 12px; animation-delay: 0.7s; }
.sp-42 { top: 85%; right: 12%; width: 16px; height: 16px; animation-delay: 2.0s; }
.sp-43 { top: 90%; right: 4%; width: 10px; height: 10px; animation-delay: 1.3s; }
.sp-44 { top: 94%; right: 10%; width: 19px; height: 19px; animation-delay: 0.4s; }
.sp-45 { top: 98%; right: 6%; width: 14px; height: 14px; animation-delay: 1.9s; }
/* ─── ANIMAÇÃO EXCLUSIVA PARA TELEMÓVEL (Mais visível!) ─── */
@keyframes pulse-twinkle-mobile {
  0%, 100% { transform: scale(0.6) rotate(0deg); opacity: 0.15; }
  50% { transform: scale(1.3) rotate(90deg); opacity: 0.25; }
}

/* ─── RESPONSIVIDADE PARA TELEMÓVEIS ─── */
@media (max-width: 768px) {
  /* 1. Escondemos apenas as 4 estrelas do topo para proteger o teu Logótipo */
  .sp-1, .sp-2, .sp-24, .sp-25 {
    display: none !important;
  }

  /* 2. Aumentamos bastante o tamanho e aplicamos a nova luz */
  .sparkle {
    width: 20px !important;  /* Ficam maiores para preencherem melhor o espaço */
    height: 20px !important;
    animation-name: pulse-twinkle-mobile !important;
  }
  
  /* 3. Empurramos as estrelas um pouco mais para o centro para não caírem fora do ecrã */
  .sp-3, .sp-4, .sp-5, .sp-6, .sp-7, .sp-8, .sp-9, .sp-10, 
  .sp-11, .sp-12, .sp-13, .sp-14, .sp-15, .sp-16, .sp-17, 
  .sp-18, .sp-19, .sp-20, .sp-21, .sp-22, .sp-23 {
    left: 8% !important;
  }

  .sp-26, .sp-27, .sp-28, .sp-29, .sp-30, .sp-31, .sp-32, .sp-33, 
  .sp-34, .sp-35, .sp-36, .sp-37, .sp-38, .sp-39, .sp-40, 
  .sp-41, .sp-42, .sp-43, .sp-44, .sp-45 {
    right: 8% !important;
  }
}
</style>

