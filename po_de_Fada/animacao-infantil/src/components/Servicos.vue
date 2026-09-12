<script setup>
import { ref } from 'vue'

// 1. Controlo do Separador Ativo ('celebracao' ou 'inspiracao')
const activeTab = ref('celebracao')

// 2. Controlo das Cartas Viradas (Flip 3D)
const flippedCards = ref({})

const toggleFlip = (id) => {
  flippedCards.value[id] = !flippedCards.value[id]
}

// 3. Mudar de separador e limpar as cartas viradas
const setTab = (tab) => {
  activeTab.value = tab
  flippedCards.value = {}
}
</script>

<template>
  <section id="servicos" class="servicos-section">
    
    <!-- ─── ONDA DE TRANSIÇÃO ─── -->
    <div class="wave-top-divider">
      <svg viewBox="0 0 1440 120" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
        <path d="M0,0L60,10.7C120,21,240,43,360,48C480,53,600,43,720,37.3C840,32,960,32,1080,42.7C1200,53,1320,75,1380,85.3L1440,96L1440,0L1380,0C1320,0,1200,0,1080,0C960,0,480,0,360,0C240,0,120,0,60,0L0,0Z" fill="#ffffff"/>
      </svg>
    </div>

    <div class="servicos-container">
      
      <!-- Topo da secção -->
      <div class="servicos-content-top">
        <span class="servicos-badge">Formas de viver a nossa magia</span>
        <h2 class="servicos-title">Do nosso reino para a vossa história!</h2>       
        <p class="servicos-instruction">Clica em cada experiência para descobrir todos os detalhes:</p>

        <!-- ─── SEPARADORES (TABS) ─── -->
        <div class="tabs-wrapper">
          <button 
            class="tab-btn" 
            :class="{ 'active': activeTab === 'celebracao' }"
            @click="setTab('celebracao')"
          >
            <svg class="tab-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3Z"/>
            </svg>
            Momentos de Celebração
          </button>

          <button 
            class="tab-btn" 
            :class="{ 'active': activeTab === 'inspiracao' }"
            @click="setTab('inspiracao')"
          >
            <svg class="tab-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
            </svg>
            Experiências que Inspiram
          </button>
        </div>
      </div>
      
      <!-- ─── 1. MOMENTOS DE CELEBRAÇÃO ─── -->
      <div v-if="activeTab === 'celebracao'" class="servicos-content-pacs grid-4">
        
        <!-- CARD 1: Magia do Despertar -->
        <div class="flip-card" :class="{ 'is-flipped': flippedCards['c1'] }" @click="toggleFlip('c1')">
          <div class="flip-card-inner">
            <div class="flip-card-front">
              <div class="card-img-wrapper">
                <img src="/galeria/servicos/Magia_despertar.jpg" alt="Magia do Despertar" class="card-img" style="transform: scale(1.5); object-position: 80% 50%;">
                <div class="card-img-overlay"></div>
              </div>
              <div class="card-front-info">
                <span class="duracao-tag">
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
                  1h20
                </span>
                <h3>Magia do Despertar</h3>
              </div>
            </div>
            <div class="flip-card-back">
              <h3>Magia do Despertar</h3>
              <p class="card-details">
                Presença da personagem escolhida, atividade personalizada, momento especial para o corte do bolo, prenda de aniversário e certificado para recordação.
              </p>
              <div class="card-footer-info">
                <span>
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
                  Até 12 crianças
                </span>
                <small>(Possibilidade de 2.ª animadora)</small>
              </div>
              <span class="btn-voltar">Fechar ↩</span>
            </div>
          </div>
        </div>

        <!-- CARD 2: Magia da Aventura -->
        <div class="flip-card" :class="{ 'is-flipped': flippedCards['c2'] }" @click="toggleFlip('c2')">
          <div class="flip-card-inner">
            <div class="flip-card-front">
              <div class="card-img-wrapper">
                <img src="/galeria/servicos/Magia_aventura.jpg" alt="Magia da Aventura" class="card-img">
                <div class="card-img-overlay"></div>
              </div>
              <div class="card-front-info">
                <span class="duracao-tag">
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
                  2h00
                </span>
                <h3>Magia da Aventura</h3>
              </div>
            </div>
            <div class="flip-card-back">
              <h3>Magia da Aventura</h3>
              <p class="card-details">
                Experiência à medida com a personagem, 2 atividades temáticas, pinturas faciais e glitter, corte do bolo, prenda, certificado e recado mágico em vídeo.
              </p>
              <div class="card-footer-info">
                <span>
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
                  Até 12 crianças
                </span>
                <small>(Possibilidade de 2.ª animadora)</small>
              </div>
              <span class="btn-voltar">Fechar ↩</span>
            </div>
          </div>
        </div>

        <!-- CARD 3: Magia Lendária -->
        <div class="flip-card" :class="{ 'is-flipped': flippedCards['c3'] }" @click="toggleFlip('c3')">
          <div class="flip-card-inner">
            <div class="flip-card-front">
              <div class="card-img-wrapper">
                <img src="/galeria/servicos/Magia_lendaria.jpg" alt="Magia Lendária" class="card-img" style="object-position: 50% 20%;">
                <div class="card-img-overlay"></div>
              </div>
              <div class="card-front-info">
                <span class="duracao-tag">
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M2 4l3 12h14l3-12-6 7-4-7-4 7-6-7z"/></svg>
                  3h00
                </span>
                <h3>Magia Lendária</h3>
              </div>
            </div>
            <div class="flip-card-back">
              <h3>Magia Lendária</h3>
              <p class="card-details">
                A mais completa! Kit adereços temáticos, 2 a 3 atividades, pinturas & glitter, vídeo recado, lembrança exclusiva Pó de Fada, bolo, prenda e certificado.
              </p>
              <div class="card-footer-info">
                <span>
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
                  Até 15 crianças
                </span>
                <small>(Possibilidade de 2.ª animadora)</small>
              </div>
              <span class="btn-voltar">Fechar ↩</span>
            </div>
          </div>
        </div>

        <!-- CARD 4: Momentos com História -->
        <div class="flip-card" :class="{ 'is-flipped': flippedCards['c4'] }" @click="toggleFlip('c4')">
          <div class="flip-card-inner">
            <div class="flip-card-front">
              <div class="card-img-wrapper">
                <img src="/galeria/servicos/Momentos_historia.jpg" alt="Momentos com História" class="card-img" style="object-position: 50% 10%;">
                <div class="card-img-overlay"></div>
              </div>
              <div class="card-front-info">
                <span class="duracao-tag">
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 19.5v-15A2.5 2.5 0 0 1 6.5 2H20v20H6.5a2.5 2.5 0 0 1 0-5H20"/></svg>
                  45 min
                </span>
                <h3>Momentos com História</h3>
              </div>
            </div>
            <div class="flip-card-back">
              <h3>Momentos com História</h3>
              <p class="card-details">
                Encontro mágico, íntimo e exclusivo para conversar, brincar e criar uma ligação especial com a personagem favorita, ao domicílio ou local privado.
              </p>
              <div class="card-footer-info">
                <span>
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
                  Até 3 crianças
                </span>
                <small>(Atenção total dedicada)</small>
              </div>
              <span class="btn-voltar">Fechar ↩</span>
            </div>
          </div>
        </div>

      </div>

      <!-- ─── 2. EXPERIÊNCIAS QUE INSPIRAM ─── -->
      <div v-if="activeTab === 'inspiracao'" class="servicos-content-pacs grid-3">
        
        <!-- CARD 1: Correio Mágico -->
        <div class="flip-card" :class="{ 'is-flipped': flippedCards['i1'] }" @click="toggleFlip('i1')">
          <div class="flip-card-inner">
            <div class="flip-card-front">
              <div class="card-img-wrapper">
                <img src="/galeria/servicos/Correio_magico.jpg" alt="Correio Mágico" class="card-img" style="object-position: 50% 20%;">
                <div class="card-img-overlay"></div>
              </div>
              <div class="card-front-info">
                <span class="duracao-tag">
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
                  Mensagem Vídeo
                </span>
                <h3>Correio Mágico</h3>
              </div>
            </div>
            <div class="flip-card-back">
              <h3>Correio Mágico</h3>
              <p class="card-details">
                Uma mensagem em vídeo gravada pela personagem favorita, personalizada para qualquer ocasião. Entregue em HD (vertical ou horizontal) até 72 horas.
              </p>
              <span class="btn-voltar">Fechar ↩</span>
            </div>
          </div>
        </div>

        <!-- CARD 2: Sonhos em Construção -->
        <div class="flip-card" :class="{ 'is-flipped': flippedCards['i2'] }" @click="toggleFlip('i2')">
          <div class="flip-card-inner">
            <div class="flip-card-front">
              <div class="card-img-wrapper">
                <img src="/galeria/servicos/Sonhos_construcao.jpg" alt="Sonhos em Construção" class="card-img">
                <div class="card-img-overlay"></div>
              </div>
              <div class="card-front-info">
                <span class="duracao-tag">
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="13.5" cy="6.5" r=".5" fill="currentColor"/><circle cx="17.5" cy="10.5" r=".5" fill="currentColor"/><circle cx="8.5" cy="7.5" r=".5" fill="currentColor"/><circle cx="6.5" cy="12.5" r=".5" fill="currentColor"/><path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10c.92 0 1.7-.72 1.7-1.65 0-.41-.16-.8-.44-1.09-.27-.29-.44-.68-.44-1.09 0-.93.75-1.68 1.68-1.68h1.92c3.08 0 5.58-2.5 5.58-5.58 0-5.02-4.48-8.91-10-8.91z"/></svg>
                  Oficinas Criativas
                </span>
                <h3>Sonhos em Construção</h3>
              </div>
            </div>
            <div class="flip-card-back">
              <h3>Sonhos em Construção</h3>
              <p class="card-details">
                Oficinas de atividades lúdicas e imersivas para despertar a imaginação e a criatividade. Aprender a brincar criando com as próprias mãos.
              </p>
              <span class="btn-voltar">Fechar ↩</span>
            </div>
          </div>
        </div>

        <!-- CARD 3: Escrito à Medida -->
        <div class="flip-card" :class="{ 'is-flipped': flippedCards['i3'] }" @click="toggleFlip('i3')">
          <div class="flip-card-inner">
            <div class="flip-card-front">
              <div class="card-img-wrapper">
                <img src="/galeria/servicos/Escrito_medida.jpg" alt="Escrito à Medida" class="card-img">
                <div class="card-img-overlay"></div>
              </div>
              <div class="card-front-info">
                <span class="duracao-tag">
                  <svg class="icon-inline" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3Z"/></svg>
                  Eventos Personalizados
                </span>
                <h3>Escrito à Medida</h3>
              </div>
            </div>
            <div class="flip-card-back">
              <h3>Escrito à Medida</h3>
              <p class="card-details">
                Atividades criadas de raiz para eventos públicos, privados, empresas e espaços. Adaptadas ao tema, ambiente e objetivo de cada momento.
              </p>
              <span class="btn-voltar">Fechar ↩</span>
            </div>
          </div>
        </div>

      </div>

    </div>        
  </section>
</template>

<style scoped>
.servicos-section {
  background-color: #faf6ff;
  padding: 140px 24px 100px 24px;
  position: relative;
}

/* ─── ONDA NO TOPO ─── */
.wave-top-divider {
  position: absolute;
  top: -1px;
  left: 0;
  width: 100%;
  line-height: 0;
  z-index: 5;
}

.wave-top-divider svg {
  width: 100%;
  height: 90px;
  display: block;
}

/* ─── CONTAINER E CABEÇALHO ─── */
.servicos-container {
  max-width: 1200px;
  margin: 0 auto;
  position: relative;
  z-index: 6;
}

.servicos-content-top {
  text-align: center;
  margin-bottom: 50px;
}

.servicos-badge {
  display: inline-block;
  background-color: #f3e8ff;
  color: #a87fff;
  padding: 6px 16px;
  border-radius: 30px;
  font-size: 0.85rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 16px;
}

.servicos-title {
  font-size: 2.8rem;
  color: #2c3e50;
  font-weight: 800;
  letter-spacing: -1px;
  margin-bottom: 8px;
}

.servicos-instruction {
  font-size: 1rem;
  color: #7f8c8d;
  font-weight: 500;
  margin-bottom: 30px;
}

/* ─── BOTÕES DOS SEPARADORES (TABS) ─── */
.tabs-wrapper {
  display: inline-flex;
  gap: 12px;
  background-color: #ffffff;
  padding: 6px;
  border-radius: 40px;
  box-shadow: 0 10px 25px rgba(153, 126, 189, 0.1);
  border: 1px solid rgba(168, 127, 255, 0.15);
}

.tab-btn {
  background: transparent;
  border: none;
  padding: 12px 24px;
  border-radius: 30px;
  font-size: 0.95rem;
  font-weight: 700;
  color: #606f7b;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 8px;
}

.tab-svg {
  width: 18px;
  height: 18px;
  color: #a87fff;
  transition: color 0.3s ease;
}

.tab-btn:hover {
  color: #a87fff;
}

.tab-btn.active {
  background-color: #a87fff;
  color: #ffffff;
  box-shadow: 0 4px 15px rgba(168, 127, 255, 0.35);
}

.tab-btn.active .tab-svg {
  color: #ffffff;
}

/* ─── GRELHA DAS CARTAS ─── */
.servicos-content-pacs {
  display: grid;
  gap: 24px;
  justify-content: center;
}

.grid-4 {
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
}

.grid-3 {
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  max-width: 1050px;
  margin: 0 auto;
}

/* ─── FLIP CARDS 3D ─── */
.flip-card {
  width: 100%;
  height: 440px;
  perspective: 1000px;
  cursor: pointer;
}

.flip-card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  text-align: center;
  transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
  transform-style: preserve-3d;
}

.flip-card.is-flipped .flip-card-inner {
  transform: rotateY(180deg);
}

.flip-card-front, .flip-card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
  border-radius: 24px;
  box-shadow: 0 10px 30px rgba(153, 126, 189, 0.08);
  border: 1px solid rgba(168, 127, 255, 0.12);
  overflow: hidden;
}

/* FRENTE */
.flip-card-front {
  background-color: #ffffff;
  display: flex;
  flex-direction: column;
}

.card-img-wrapper {
  position: relative;
  width: 100%;
  height: 68%;
  overflow: hidden;
}

.card-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.card-img-overlay {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background: linear-gradient(180deg, rgba(0,0,0,0) 50%, rgba(44, 62, 80, 0.4) 100%);
}

.card-front-info {
  height: 32%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 12px 16px;
  background-color: #ffffff;
}

.duracao-tag {
  font-size: 0.8rem;
  font-weight: 700;
  color: #a87fff;
  background-color: #f3e8ff;
  padding: 4px 12px;
  border-radius: 20px;
  margin-bottom: 6px;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.icon-inline {
  width: 14px;
  height: 14px;
  stroke-width: 2.2;
}

.card-front-info h3 {
  font-size: 1.2rem;
  color: #2c3e50;
  font-weight: 800;
  margin: 0;
}

/* TRÁS */
.flip-card-back {
  background: #ffffff;
  transform: rotateY(180deg);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  padding: 28px 20px;
  border: 2px solid #e8dbff;
}

.flip-card-back h3 {
  font-size: 1.3rem;
  color: #a87fff;
  font-weight: 800;
  margin-bottom: 8px;
}

.card-details {
  font-size: 0.92rem;
  color: #606f7b;
  line-height: 1.5;
  margin: 0;
}

.card-footer-info {
  background-color: #faf6ff;
  padding: 8px 14px;
  border-radius: 12px;
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.card-footer-info span {
  font-size: 0.85rem;
  font-weight: 700;
  color: #2c3e50;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
}

.card-footer-info small {
  font-size: 0.75rem;
  color: #7f8c8d;
}

.btn-voltar {
  font-size: 0.85rem;
  font-weight: 700;
  color: #7f8c8d;
  background-color: #faf6ff;
  padding: 6px 16px;
  border-radius: 20px;
  transition: all 0.2s ease;
}

.flip-card:hover .btn-voltar {
  color: #a87fff;
  background-color: #f3e8ff;
}

.flip-card:not(.is-flipped):hover .flip-card-inner {
  transform: translateY(-8px);
  box-shadow: 0 20px 40px rgba(153, 126, 189, 0.15);
}

/* ─── RESPONSIVIDADE ─── */
@media (max-width: 992px) {
  .servicos-title { font-size: 2.2rem; }
  .tabs-wrapper { flex-direction: column; width: 100%; border-radius: 20px; }
  .tab-btn { width: 100%; justify-content: center; }
  .wave-top-divider svg { height: 50px; }
  .flip-card { height: 420px; }
}
</style>