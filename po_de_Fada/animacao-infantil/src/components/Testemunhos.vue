<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

/* ─── 1. FOTOS DO CARROSEL ─── */
const fotosEventos = ref([
  {
    url: '/galeria/testemunhos/Atelie_Infantil.jpg',
    legenda: 'Atividades lúdicas em eventos'
  },
  {
    url: '/galeria/testemunhos/Banhos_Velhos_2025.jpg',
    legenda: 'Oficina Criativa inspirada na temática do Evento - Banhos Velhos, Guimarães'
  },
  {
    url: '/galeria/testemunhos/Pessoas_momentos.jpg',
    legenda: 'Um privilégio fazer parte das vossas histórias, pessoas e momentos ❤️'
  },
  {
    url: '/galeria/testemunhos/Comiccon_2025.jpg',
    legenda: 'Personagens Vivos - ComiCon Kids, Guimarães e Pombal'
  },
  {
    url: '/galeria/testemunhos/Gaia_ipo.jpg',
    legenda: 'Fomos espalhar sorrisos e abraços à Gala dos Resistentes (IPO) ✨'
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
const currentComentario = ref(0)

const listaComentarios = ref([
  {
    nome: 'Papás da Emma',
    evento: 'Aniversário',
    estrelas: '⭐⭐⭐⭐⭐',
    texto: `Obrigada @podefadanimacao. Não podíamos ter escolhido melhor, para este dia tão especial! 🧚🏻‍♀️

Quando pensamos em tornar este aniversário da Emma num momento de entrega das chupetas, nunca pensamos ser possível, nem que pudesse ser tão mas tão mágico e lindo!

Obrigada novamente pela magia que trouxeste à festa, e acima de tudo, à nossa Emma ✨`
  },
  {
    nome: 'Papás da Lea',
    evento: 'Aniversário',
    estrelas: '⭐⭐⭐⭐⭐',
    texto: `Boa tarde querida Pó de Fada. Deixamos passar umas horas para resfriar os sentimentos de plenitude, mas o que é certo é que esse sentimento não desvanece, toda a colaboração e esforço foi incansável e conseguiram criar memórias maravilhosas e eternas nos corações de todos os meninos convidados em especial da nossa Lea... Sem dúvida alguma fizemos a melhor escolha para contar convosco neste dia tão especial❤️

Estamos gratos a vocês desde aqui até à Terra do Nunca ida e volta!`
  },
  {
    nome: 'Papás da Beatriz',
    evento: 'Aniversário',
    estrelas: '⭐⭐⭐⭐⭐',
    texto: `Desde já agradecer a ti pelo cuidado, pelo carinho e pela magia que trouxeste ao aniversário da Beatriz. Foi uma tarde de muita animação e não houve um único momento que não fosse memorável. Obrigado pela ajuda com o momento de desapego da chupeta, foi um dos pontos mais importantes e que está, para já, a correr muito bem. 

Estamos já a pensar na próxima festa e claro que já temos uma animação mais que preferida. Acabamos o day com o coração cheio e como a Bea diz "fui muito feliz na minha festa com a Elsa"! 🩵❄️`
  }
])

const proxComentario = () => {
  currentComentario.value = (currentComentario.value + 1) % listaComentarios.value.length
}

const comentarioAnterior = () => {
  currentComentario.value = (currentComentario.value - 1 + listaComentarios.value.length) % listaComentarios.value.length
}
</script>

<template>
  <section id="testemunhos" class="testemunhos-section">
    
    <!-- ─── ONDA NO TOPO ─── -->
    <div class="wave-top-testemunhos">
      <svg viewBox="0 0 1440 120" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
        <path d="M0,0L60,10.7C120,21,240,43,360,48C480,53,600,43,720,37.3C840,32,960,32,1080,42.7C1200,53,1320,75,1380,85.3L1440,96L1440,0L1380,0C1320,0,1200,0,1080,0C960,0,480,0,360,0C240,0,120,0,60,0L0,0Z" fill="#ffffff"/>
      </svg>
    </div>

    <div class="testemunhos-container">
      
      <!-- Cabeçalho -->
      <div class="testemunhos-header">
        <span class="testemunhos-badge">Galeria & Feedback</span>
        
        <h2 class="testemunhos-title">
          Um pedacinho das nossas Histórias
          <svg class="titulo-icon-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M4 19.5v-15A2.5 2.5 0 0 1 6.5 2H20v20H6.5a2.5 2.5 0 0 1 0-5H20"/>
            <path d="m12 8 1 2 2 1-2 1-1 2-1-2-2-1 2-1z"/>
          </svg>
        </h2>
        
        <p class="testemunhos-subtitle">
          Por trás de cada fotografia existe uma história, crianças felizes e momentos pensados e executados com amor. Descubra algumas das aventuras que já fizeram parte do nosso mundo mágico ✨
        </p>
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

        <button class="nav-btn prev-btn" @click="fotoAnterior">❮</button>
        <button class="nav-btn next-btn" @click="proxFoto">❯</button>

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

      <!-- ─── CARROSEL DE COMENTÁRIOS ─── -->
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

        <button class="nav-btn prev-btn" @click="comentarioAnterior">❮</button>
        <button class="nav-btn next-btn" @click="proxComentario">❯</button>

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
  background-color: #faf6ff;
  padding: 140px 24px 100px 24px;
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
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

/* Estilo do novo ícone do título */
.titulo-icon-svg {
  width: 34px;
  height: 34px;
  color: #a87fff;
  flex-shrink: 0;
}

.testemunhos-subtitle {
  font-size: 1.1rem;
  color: #7f8c8d;
  max-width: 800px;
  margin: 0 auto;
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
  /* Aumentar o padding inferior de 20px para 45px */
  padding: 24px 30px 45px 30px;
  background: linear-gradient(180deg, rgba(0,0,0,0) 0%, rgba(44, 62, 80, 0.85) 100%);
  color: #ffffff;
  font-weight: 600;
  font-size: 1.05rem;
  text-align: center; /* Garante que o texto fica equilibrado sobre os pontos */
}

/* ─── 2. CARROSEL DE COMENTÁRIOS ─── */
.comentarios-wrapper {
  position: relative;
  max-width: 800px;
  margin: 0 auto;
  padding: 50px 80px 60px 80px;
  background: #ffffff;
  border-radius: 28px;
  box-shadow: 0 20px 40px rgba(153, 126, 189, 0.12);
  border: 1px solid rgba(168, 127, 255, 0.1);
}

.review-cards {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
}

.card-stars {
  font-size: 1.3rem;
  margin-bottom: 16px;
  text-align: center;
}

.review-quote {
  width: 100%;
  font-size: 1.05rem;
  color: #2c3e50;
  line-height: 1.7;
  font-style: italic;
  margin-bottom: 24px;
  white-space: pre-line;
  text-align: left;
}

.review-author {
  margin-top: 10px;
  text-align: center;
  width: 100%;
}

.review-author strong {
  display: block;
  color: #a87fff;
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 4px;
}

.review-author span {
  display: block;
  font-size: 0.9rem;
  color: #7f8c8d;
}

/* ─── BOTÕES DE NAVEGAÇÃO ─── */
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
  transform: translateX(-50%);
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

/* ─── RESPONSIVIDADE ─── */
@media (max-width: 768px) {
  .carousel-display { height: 280px; }
  .testemunhos-title { font-size: 2rem; flex-wrap: wrap; }
  .titulo-icon-svg { width: 28px; height: 28px; }
  .wave-top-testemunhos svg { height: 50px; }
  .comentarios-wrapper { padding: 40px 40px 60px 40px; }
  .prev-btn { left: 10px; }
  .next-btn { right: 10px; }
}
</style>