<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

/* ─── 1. Comentarios DO CARROSEL ─── */
const currentComentario = ref(0)

/* Funções para avançar e recuar nos comentários */
const proxComentario = () => {
  currentComentario.value = (currentComentario.value + 1) % listaComentarios.value.length
}

const comentarioAnterior = () => {
  currentComentario.value = (currentComentario.value - 1 + listaComentarios.value.length) % listaComentarios.value.length
}

/* ─── 1. FOTOS DO CARROSEL ─── */
const fotosEventos = ref([
  {
    url: 'https://images.unsplash.com/photo-1530103862676-de8c9debad1d?w=800',
    legenda: 'legenda'
  },
  {
    url: 'https://images.unsplash.com/photo-1513151233558-d860c5398176?w=800',
    legenda: 'legenda'
  },
  {
    url: 'https://images.unsplash.com/photo-1527529482837-4698179dc6ce?w=800',
    legenda: 'legenda'
  }
])

const currentSlide = ref(0)

const proxFoto = () => {
  currentSlide.value = (currentSlide.value + 1) % fotosEventos.value.length
}

const fotoAnterior = () => {
  currentSlide.value = (currentSlide.value - 1 + fotosEventos.value.length) % fotosEventos.value.length
}

let timer = null
onMounted(() => {
  timer = setInterval(proxFoto, 5000)
})
onUnmounted(() => {
  clearInterval(timer)
})

/* ─── 2. COMENTÁRIOS / AVALIAÇÕES ─── */
const listaComentarios = ref([
  {
    nome: 'nome',
    evento: 'acontecimento',
    estrelas: '⭐⭐⭐⭐⭐',
    texto: 'texto'
  },
   {
    nome: 'nome',
    evento: 'acontecimento',
    estrelas: '⭐⭐⭐⭐⭐',
    texto: 'texto'
  }
])
</script>

<template>
  <section id="testemunhos" class="testemunhos-section">
    
    <!-- ─── ONDA NO TOPO (Encaixa no fundo branco das Dúvidas) ─── -->
    <div class="wave-top-testemunhos">
      <svg viewBox="0 0 1440 120" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
        <path d="M0,0L60,10.7C120,21,240,43,360,48C480,53,600,43,720,37.3C840,32,960,32,1080,42.7C1200,53,1320,75,1380,85.3L1440,96L1440,0L1380,0C1320,0,1200,0,1080,0C960,0,840,0,720,0C600,0,480,0,360,0C240,0,120,0,60,0L0,0Z" fill="#ffffff"/>
      </svg>
    </div>

    <div class="testemunhos-container">
      
      <!-- Cabeçalho -->
      <div class="testemunhos-header">
        <span class="testemunhos-badge">Galeria & Feedback</span>
        <h2 class="testemunhos-title">Momentos Que Marcam</h2>
        <p class="testemunhos-subtitle">Espreita a magia dos nossos eventos passados</p>
      </div>

      <!-- ─── CARROSEL DE FOTOS ─── -->
      <div class="carousel-wrapper">
        <div class="carousel-display">
          <img 
            :src="fotosEventos[currentSlide].url" 
            :alt="fotosEventos[currentSlide].legenda" 
            class="carousel-img"
          />
          <div class="carousel-caption">
            <p>{{ fotosEventos[currentSlide].legenda }}</p>
          </div>
        </div>

        <!-- Botões de Navegação para fotos-->
        <button class="nav-btn prev-btn" @click="fotoAnterior">❮</button>
        <button class="nav-btn next-btn" @click="proxFoto">❯</button>

        <!-- Indicadores (Pontinhos) -->
        <div class="carousel-dots">
          <span 
            v-for="(foto, index) in fotosEventos" 
            :key="index"
            class="dot"
            :class="{ 'active': currentSlide === index }"
            @click="currentSlide = index"
          ></span>
        </div>
      </div>


      <!Carrosel de comentarios!>
      <div class="comentarios-wrapper">
        <div class="review-cards">
          <div class="card-stars">
            {{ listaComentarios[currentComentario].estrelas }}
          </div>
          <p class="review-quote">
            "{{ listaComentarios[currentComentario].texto }}"
          </p>
          <div class="review-author">
            <strong>{{ listaComentarios[currentComentario].nome }}</strong>
            <span>{{ listaComentarios[currentComentario].evento }}</span>
          </div>
          </div>
        

      <!-- Botões de Navegação para comentarios-->
          <button class="nav-btn prev-btn" @click="comentarioAnterior">❮</button>
          <button class="nav-btn next-btn" @click="proxComentario">❯</button>

        <!-- Indicadores (Pontinhos) -->
          <div class="carousel-dots">
            <span 
              v-for="(comentario, index) in listaComentarios" 
              :key="index"
              class="dot"
              :class="{ 'active': currentComentario === index }"
              @click="currentComentario = index"
            ></span>
          </div>
        </div>
      </div>
  </section>
</template>

<style scoped>
/* ─── SECÇÃO PRINCIPAL ─── */
.testemunhos-section {
  background-color: #faf6ff; /* Fundo lilás suave */
  padding: 140px 24px 100px 24px; /* Padding extra no topo para a onda */
  position: relative;
  z-index: 5;
}

/* ─── ESTILO DA ONDA DO TOPO ─── */
.wave-top-testemunhos {
  position: absolute;
  top: -1px;
  left: 0;
  width: 100%;
  line-height: 0;
  z-index: 6;
}

.wave-top-testemunhos svg {
  width: 100%;
  height: 90px;
  display: block;
}

/* ─── CONTAINER GERAL ─── */
.testemunhos-container {
  max-width: 1000px;
  margin: 0 auto;
  position: relative;
  z-index: 7;
}

/* ─── CABEÇALHO ─── */
.testemunhos-header {
  text-align: center;
  margin-bottom: 50px;
}

.testemunhos-badge {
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

.testemunhos-title {
  font-size: 2.8rem;
  color: #2c3e50;
  font-weight: 800;
  margin-bottom: 8px;
}

.testemunhos-subtitle {
  font-size: 1.1rem;
  color: #7f8c8d;
}

/* ─── 1. CARROSEL DE FOTOS ─── */
.carousel-wrapper {
  position: relative;
  max-width: 800px;
  margin: 0 auto 70px auto;
  border-radius: 28px;
  overflow: hidden;
  box-shadow: 0 20px 40px rgba(153, 126, 189, 0.15);
  background-color: #ffffff;
}

.carousel-display {
  position: relative;
  height: 420px;
  width: 100%;
}

.carousel-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: all 0.5s ease-in-out;
}

.carousel-caption {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  padding: 20px 30px;
  background: linear-gradient(180deg, rgba(0,0,0,0) 0%, rgba(44, 62, 80, 0.8) 100%);
  color: #ffffff;
  font-weight: 600;
  font-size: 1.1rem;
}

/* ─── 2. CARROSEL DE COMENTÁRIOS (CAIXA PRINCIPAL) ─── */
.comentarios-wrapper {
  position: relative;
  max-width: 800px;
  margin: 0 auto;
  padding: 50px 80px 60px 80px; /* Padding extra nos lados (80px) para afastar do texto! */
  background: #ffffff;
  border-radius: 28px;
  box-shadow: 0 20px 40px rgba(153, 126, 189, 0.12);
  border: 1px solid rgba(168, 127, 255, 0.1);
  text-align: center; /* Centraliza todo o texto do comentário */
}

.review-cards {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.card-stars {
  font-size: 1.3rem;
  margin-bottom: 16px;
}

.review-quote {
  font-size: 1.1rem;
  color: #2c3e50;
  line-height: 1.6;
  font-style: italic;
  margin-bottom: 24px;
}

.review-author {
  margin-top: 10px;
}

.review-author strong {
  display: block; /* Garante que o nome fica numa linha própria */
  color: #a87fff;
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 4px;
}

.review-author span {
  display: block; /* Garante que o acontecimento fica na linha de baixo */
  font-size: 0.9rem;
  color: #7f8c8d;
}

/* ─── BOTÕES DE NAVEGAÇÃO (SETAS) ─── */
.nav-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(255, 255, 255, 0.9);
  border: 1px solid rgba(168, 127, 255, 0.2);
  width: 46px;
  height: 46px;
  border-radius: 50%;
  font-size: 1.2rem;
  color: #2c3e50;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  z-index: 10;
}

.nav-btn:hover {
  background: #a87fff;
  color: #ffffff;
  transform: translateY(-50%) scale(1.1);
}

.prev-btn { left: 20px; }
.next-btn { right: 20px; }

/* ─── PONTINHOS (INDICADORES) ─── */
.carousel-dots {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%); /* Centraliza os pontinhos no fundo da caixa */
  display: flex;
  gap: 8px;
  z-index: 10;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(168, 127, 255, 0.3);
  cursor: pointer;
  transition: all 0.3s ease;
}

.dot.active {
  background: #a87fff;
  width: 24px;
  border-radius: 10px;
}

/* ─── ADAPTAÇÃO PARA TELEMÓVEL ─── */
@media (max-width: 768px) {
  .carousel-display { height: 280px; }
  .testemunhos-title { font-size: 2.2rem; }
  .wave-top-testemunhos svg { height: 50px; }
  .comentarios-wrapper { padding: 40px 50px 60px 50px; }
  .prev-btn { left: 10px; }
  .next-btn { right: 10px; }
}
</style>