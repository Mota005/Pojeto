<script setup>
/* Componente Sobre Nós - Pó de Fada */
</script>

<template>
  <section id="sobre" class="sobre-section">
    <div class="sobre-container">
      
      <!-- 1. COLUNA DA ESQUERDA: FOTO COM DETALHE 3D -->
      <div class="sobre-image-side">
        <div class="image-wrapper">
          <div class="decor-card"></div>
          <img 
            src="\galeria\sobre\Sobre.jpg" 
            alt="Momentos mágicos Pó de Fada" 
            class="sobre-img"
          >
        </div>
      </div>

      <!-- 2. COLUNA DA DIREITA: TEXTO E VALORES -->
      <div class="sobre-content-side">
        <span class="sobre-badge">A Nossa História</span>
        
        <h2 class="sobre-title">Criamos memórias que duram para sempre!</h2>
        
        <p class="sobre-text">
          Fé, confiança e… <strong>Pó de Fada!</strong>
        </p>

        <p class="sobre-text">
          Reza a lenda que somos um reino escondido entre o mundo real e a fantasia. Um lugar onde os sonhos encontram espaço para crescer, onde os sorrisos abrem portas a novas aventuras e onde cada história é criada à imagem de quem a vive. Todas as crianças são únicas e merecem experiências pensadas para refletir a sua personalidade, os seus sonhos e a sua própria magia.
        </p>
        
        <p class="sobre-text">
          No nosso reino, as personagens ganham vida, as brincadeiras transformam-se em verdadeiros momentos de descoberta, e os instantes vividos tornam-se memórias que serão relembradas para sempre.
        </p>

        <p class="sobre-text">
          A próxima história mágica pode ser a vossa… <strong>vamos escrevê-la juntos?</strong>
        </p>

        <!-- A GRELHA DOS VALORES DA MARCA -->
        <div class="valores-grid">
          
          <!-- Bloco 1: Detalhes -->
          <div class="valor-card">
            <div class="valor-icon-wrapper">
              <svg class="valor-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3Z"/>
                <path d="M5 3v4"/>
                <path d="M19 17v4"/>
                <path d="M3 5h4"/>
                <path d="M17 19h4"/>
              </svg>
            </div>
            <h3>Detalhes</h3>
            <p class="valor-desc">Não há fórmulas iguais para todos!</p>
          </div>

          <!-- Bloco 2: Imaginação -->
          <div class="valor-card">
            <div class="valor-icon-wrapper">
              <svg class="valor-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M6 9a6 6 0 1 1 12 0c0 4.97-2.686 9-6 9s-6-4.03-6-9Z"/>
                <path d="M12 18v4"/>
                <path d="M10 22h4"/>
              </svg>
            </div>
            <h3>Imaginação</h3>
            <p class="valor-desc">A brincar também se aprende!</p>
          </div>

          <!-- Bloco 3: Histórias -->
          <div class="valor-card">
            <div class="valor-icon-wrapper">
              <svg class="valor-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M4 19.5v-15A2.5 2.5 0 0 1 6.5 2H20v20H6.5a2.5 2.5 0 0 1 0-5H20"/>
                <path d="M12 6v7"/>
                <path d="M9 9h6"/>
              </svg>
            </div>
            <h3>Histórias</h3>
            <p class="valor-desc">A magia de hoje são as recordações de amanhã!</p>
          </div>

        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
/* ─── ESTRUTURA PRINCIPAL ─── */
.sobre-section {
  background-color: #ffffff; 
  padding: 100px 24px;
  position: relative;
}

.sobre-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 80px;
}

/* ─── COLUNA DA FOTO (ESQUERDA) ─── */
.sobre-image-side {
  flex: 1;
  display: flex;
  justify-content: center;
}

.image-wrapper {
  position: relative;
  width: 100%;
  max-width: 400px;
}

.decor-card {
  position: absolute;
  top: 25px;
  left: -25px;
  width: 100%;
  height: 100%;
  background-color: #f3e8ff;
  border-radius: 24px;
  z-index: 1;
}

.sobre-img {
  position: relative;
  z-index: 2;
  width: 100%;
  height: 460px;
  object-fit: cover;
  border-radius: 24px;
  box-shadow: 0 15px 35px rgba(153, 126, 189, 0.15);
}

/* ─── COLUNA DO TEXTO (DIREITA) ─── */
.sobre-content-side {
  flex: 1.2;
  text-align: left;
}

.sobre-badge {
  display: inline-block;
  background-color: #f3e8ff;
  color: #a87fff;
  padding: 6px 16px;
  border-radius: 30px;
  font-size: 0.85rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 20px;
}

.sobre-title {
  font-size: 2.8rem;
  color: #2c3e50;
  font-weight: 800;
  line-height: 1.2;
  margin-bottom: 24px;
  letter-spacing: -1px;
}

.sobre-text {
  font-size: 1.1rem;
  color: #606f7b;
  line-height: 1.7;
  margin-bottom: 20px;
}

/* ─── GRELHA DOS CARTÕES DE VALORES ─── */
.valores-grid {
  display: flex;
  gap: 16px;
  margin-top: 36px;
  height: 175px; 
}

.valor-card {
  flex: 1;
  position: relative;
  background-color: #faf6ff;
  padding: 20px 12px;
  border-radius: 20px;
  text-align: center;
  border: 1px solid rgba(168, 127, 255, 0.1);
  transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), 
              background-color 0.3s ease, 
              box-shadow 0.3s ease;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  /* Alinha os itens a partir do topo dentro da altura fixa */
  justify-content: flex-start; 
  padding-top: 24px;
}

/* ÍCONES SVG */
.valor-icon-wrapper {
  width: 46px;
  height: 46px;
  background-color: #f3e8ff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  margin-bottom: 8px;
}

.valor-svg {
  width: 22px;
  height: 22px;
  color: #a87fff;
  transition: all 0.3s ease;
}

.valor-card h3 {
  font-size: 1.05rem;
  color: #2c3e50;
  font-weight: 800;
  margin: 0;
}

/* FRASE (EM POSIÇÃO ABSOLUTA - Zero impacto no tamanho do layout!) */
.valor-desc {
  position: absolute;
  bottom: 16px;
  left: 10px;
  right: 10px;
  font-size: 0.8rem;
  color: #a87fff;
  font-weight: 600;
  line-height: 1.3;
  margin: 0;
  
  /* Escondido sem ocupar espaço */
  opacity: 0;
  transform: translateY(6px);
  transition: opacity 0.3s ease, transform 0.3s ease;
  pointer-events: none;
}

/* ─── EFEITO DE HOVER ─── */
.valor-card:hover {
  /* Cresce para CIMA sem alterar a altura do pai (a onda fica parada) */
  transform: translateY(-8px);
  background-color: #ffffff;
  box-shadow: 0 15px 30px rgba(168, 127, 255, 0.22);
  border-color: rgba(168, 127, 255, 0.35);
}

.valor-card:hover .valor-icon-wrapper {
  background-color: #a87fff;
  transform: scale(1.05);
}

.valor-card:hover .valor-svg {
  color: #ffffff;
}

.valor-card:hover .valor-desc {
  opacity: 1;
  transform: translateY(0);
}

/* ─── RESPONSIVIDADE ─── */
@media (max-width: 992px) {
  .sobre-container {
    flex-direction: column;
    gap: 50px;
    padding: 0 12px;
  }

  .sobre-content-side {
    text-align: center;
  }

  .sobre-title {
    font-size: 2.2rem;
  }

  .image-wrapper {
    max-width: 320px;
  }

  .sobre-img {
    height: 380px;
  }

  .valores-grid {
    height: auto;
    flex-wrap: wrap;
  }

  .valor-card {
    padding-bottom: 50px;
  }
}
</style>