<script setup>
import { ref } from 'vue'

// O CONTROLO DA ABERTURA: Guarda o número da pergunta aberta (null = todas fechadas)
const openIndex = ref(null)

const toggleDuvida = (index) => {
  openIndex.value = openIndex.value === index ? null : index
}

/* ─── LISTA COMPLETA DE DÚVIDAS ─── */
const listaDuvidas = ref([
  {
    pergunta: 'Só existem princesas?',
    resposta: 'Não. O nosso lema é “Magia de todos os mundos, para todos os Sonhos!” e é exatamente esse o nosso objetivo. Apesar de adorarmos princesas (e serem as mais requisitadas), trabalhamos diariamente para levar magia de outros mundos para a vossa história.'
  },
  {
    pergunta: 'Então, que personagens posso escolher?',
    resposta: 'A Pó de Fada é um projeto recente e em construção, o que significa que vão chegando novas personagens ao nosso reportório. Os vossos pedidos também nos ajudam a definir as próximas escolhas, por isso, falem connosco e tentaremos concretizar o vosso pedido.\n\nTrabalhamos maioritariamente com personagens da Disney, animes e filmes de fantasia, mas nada como um novo desafio. Enviem-nos mensagem.'
  },
  {
    pergunta: 'Só pode ir uma personagem à festa?',
    resposta: 'Cada celebração é pensada de forma personalizada e, por isso, é possível avaliar a presença de mais do que uma personagem. Caso tenham esse sonho para a vossa festa, falem connosco para analisarmos a melhor forma de tornar essa magia possível, juntamente com a nossa equipa.'
  },
  {
    pergunta: 'Fazem Pinturas Faciais?',
    resposta: 'Sim, as pinturas estão incluídas nos packs “Magia da Aventura” e “Magia Lendária”, mas podem ser adicionadas como extra a outros momentos. Dependendo do número de crianças, poderá ser necessária uma segunda animadora para assegurar este serviço.\n\nTodas as tintas e materiais utilizados são antialérgicos, adequados a crianças e esterilizados após cada festa. Também temos glitters.'
  },
  {
    pergunta: 'Como são as atividades que trazem para as festas?',
    resposta: 'Personalizadas! O que significa que todas as atividades são totalmente alinhadas ao tema e definidas em conjunto com quem nos contrata. Sugerimos sempre atividades que estimulem a criatividade e que permitam às crianças ter contacto com materiais diferentes.\n\nPensamos com carinho nas atividades que apresentamos e avançamos com o que fizer mais sentido para vocês.'
  },
  {
    pergunta: 'Quanto tempo duram as vossas animações?',
    resposta: 'Todas as nossas visitas têm um tempo determinado. No entanto, se precisarem que permaneçamos mais tempo, podemos tentar ajustar o horário consoante a nossa disponibilidade.'
  },
  {
    pergunta: 'Com quanto tempo de antecedência devo agendar a vossa presença?',
    resposta: 'Quanto mais cedo, melhor. Tudo dependerá da nossa disponibilidade para a data que precisarem. Algumas datas são mais procuradas e os fins de semana costumam preencher primeiro. Se já têm uma data em mente, convidamo-vos a falar connosco com antecedência para começarmos a preparar a vossa história.'
  },
  {
    pergunta: 'Ao pedir orçamento, a data fica reservada?',
    resposta: 'Para sermos justos com todas as famílias, a data só fica oficialmente guardada após a confirmação da reserva e o pagamento do valor de sinal. A partir daí, podem ter a certeza de que o vosso momento ficará reservado para levarmos a magia até vocês!'
  },
  {
    pergunta: 'Até onde levam a vossa magia?',
    resposta: 'O nosso reino fica em Guimarães, o berço de Portugal! Mas a magia da Pó de Fada não conhece fronteiras! Levamos as nossas personagens e experiências a qualquer lugar onde haja espaço para sonhar. Para eventos fora da nossa área base, aplicamos uma taxa de deslocação, calculada de acordo com a distância e sempre informada previamente.'
  },
  {
    pergunta: 'O que acontece em caso de desistência ou imprevisto?',
    resposta: 'A caução corresponde à reserva da vossa data e, por isso, não é reembolsável, exceto em situações em que a animação não se realize por motivos da nossa responsabilidade ou por uma situação que consideremos devidamente justificada.\n\nSempre que possível, poderá ser feito o reagendamento do serviço para uma nova data, sem custos adicionais, mediante disponibilidade da nossa agenda.'
  },
  {
    pergunta: 'Posso ter outros serviços presentes na mesma festa?',
    resposta: 'Claro que sim! Acreditamos que uma festa especial nasce da união de diferentes detalhes e profissionais que trabalham juntos para criar uma experiência única!\n\nPedimos apenas que nos informem previamente caso exista algum serviço semelhante ao nosso (como pinturas faciais ou outras personagens) ou algum momento planeado em simultâneo com a nossa presença. Desta forma, conseguimos articular tudo da melhor forma e garantir que todos contribuem para que a magia aconteça.'
  }
])
</script>

<template>
  <section id="duvidas" class="duvidas-section">
    
    <!-- ONDA DE TRANSIÇÃO -->
    <div class="wave-top-duvidas">
      <svg viewBox="0 0 1440 120" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
        <path d="M0,32L60,42.7C120,53,240,75,360,80C480,85,600,75,720,64C840,53,960,43,1080,48C1200,53,1320,75,1380,85.3L1440,96L1440,120L1380,120C1320,120,1200,120,1080,120C960,120,840,120,720,120C600,120,480,120,360,120C240,120,120,120,60,120L0,120Z" fill="#ffffff"/>
      </svg>
    </div>

    <div class="duvidas-container">
      
      <!-- Cabeçalho -->
      <div class="duvidas-header">
        <span class="duvidas-badge">FAQ</span>
        <h2 class="duvidas-title">Dúvidas Frequentes</h2>
        <p class="duvidas-subtitle">Esclarece os pormenores e deixa a preocupação connosco</p>
      </div>

      <!-- Lista de Acordéons -->
      <div class="accordion-wrapper">
        <div 
          v-for="(item, index) in listaDuvidas" 
          :key="index"
          class="accordion-item"
          :class="{ 'is-open': openIndex === index }"
        >
          <!-- Pergunta (Botão Clicável) -->
          <button class="accordion-trigger" @click="toggleDuvida(index)">
            <span class="question-text">{{ item.pergunta }}</span>
            <span class="arrow-icon">✨</span>
          </button>

          <!-- Resposta (Animação Suave por CSS Grid) -->
          <div class="accordion-content">
            <div class="accordion-content-inner">
              <p>{{ item.resposta }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Bloco de Contacto Final (CTA) -->
      <div class="duvidas-footer-cta">
        <div class="cta-box">
          <div class="cta-text">
            <h3>Ainda ficaste com alguma questão por responder?</h3>
            <p>Não hesites! Entra em contacto connosco e planeamos tudo juntos.</p>
          </div>
          <a href="#contacto" class="btn-cta-contacto">
            Falar com a Fada ✉
          </a>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
.duvidas-section {
  background-color: #ffffff;
  padding: 100px 24px 100px 24px;
  position: relative;
  z-index: 5;
}

/* ─── ONDA NO TOPO ─── */
.wave-top-duvidas {
  position: absolute;
  top: -95px;
  left: 0;
  width: 100%;
  line-height: 0;
  z-index: 6;
}

.wave-top-duvidas svg {
  width: 100%;
  height: 96px;
  display: block;
}

/* ─── CONTAINER PRINCIPAL ─── */
.duvidas-container {
  max-width: 800px;
  margin: 0 auto;
  position: relative;
  z-index: 7;
}

.duvidas-header {
  text-align: center;
  margin-bottom: 50px;
}

.duvidas-badge {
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

.duvidas-title {
  font-size: 2.8rem;
  color: #2c3e50;
  font-weight: 800;
  letter-spacing: -1px;
  margin-bottom: 10px;
}

.duvidas-subtitle {
  font-size: 1.1rem;
  color: #7f8c8d;
}

/* ESTRUTURA DO ACORDÉON */
.accordion-wrapper {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 60px;
}

.accordion-item {
  background-color: #faf6ff;
  border-radius: 18px;
  border: 1px solid rgba(168, 127, 255, 0.08);
  overflow: hidden;
  transition: all 0.3s ease;
}

.accordion-trigger {
  width: 100%;
  background: none;
  border: none;
  padding: 24px 28px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  text-align: left;
  cursor: pointer;
  outline: none;
}

.question-text {
  font-size: 1.15rem;
  font-weight: 700;
  color: #2c3e50;
  transition: color 0.3s ease;
}

.arrow-icon {
  font-size: 1.2rem;
  transition: transform 0.4s ease;
  display: inline-block;
}

/* Efeitos ao passar o rato (Hover) */
.accordion-item:hover {
  border-color: rgba(168, 127, 255, 0.25);
  background-color: #f6eeff;
}

/* ESTADO ABERTO */
.accordion-item.is-open {
  background-color: #ffffff;
  border-color: #e8dbff;
  box-shadow: 0 10px 30px rgba(153, 126, 189, 0.08);
}

.accordion-item.is-open .question-text {
  color: #a87fff;
}

.accordion-item.is-open .arrow-icon {
  transform: rotate(180deg) scale(1.2);
}

/* ANIMAÇÃO DE ALTURA (CSS GRID) */
.accordion-content {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.accordion-item.is-open .accordion-content {
  grid-template-rows: 1fr;
}

.accordion-content-inner {
  overflow: hidden;
}

.accordion-content-inner p {
  padding: 0 28px 24px 28px;
  font-size: 1rem;
  color: #606f7b;
  line-height: 1.6;
  margin: 0;
  white-space: pre-line; /* Garante que os parágrafos com \n ficam formatados */
}

/* BLOCO DE CONTACTO FINAL (CTA) */
.duvidas-footer-cta {
  margin-top: 50px;
}

.cta-box {
  background: linear-gradient(135deg, #fbf9ff 0%, #f3e8ff 100%);
  border: 1px dashed #c1d9ff;
  border-radius: 24px;
  padding: 32px 40px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 30px;
}

.cta-text h3 {
  font-size: 1.3rem;
  color: #2c3e50;
  font-weight: 700;
  margin: 0 0 6px 0;
}

.cta-text p {
  font-size: 1rem;
  color: #7f8c8d;
  margin: 0;
}

.btn-cta-contacto {
  background: linear-gradient(135deg, #a87fff 0%, #c1d9ff 100%);
  color: #ffffff;
  text-decoration: none;
  padding: 14px 28px;
  border-radius: 50px;
  font-weight: 700;
  font-size: 1rem;
  box-shadow: 0 6px 20px rgba(168, 127, 255, 0.25);
  white-space: nowrap;
  transition: all 0.3s ease;
}

.btn-cta-contacto:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(168, 127, 255, 0.35);
}

/* RESPONSIVIDADE (MOBILE) */
@media (max-width: 768px) {
  .duvidas-title { font-size: 2.2rem; }
  .cta-box { flex-direction: column; text-align: center; padding: 30px 20px; }
  .btn-cta-contacto { width: 100%; text-align: center; }
  .question-text { font-size: 1rem; }
  .wave-top-duvidas { top: -49px; }
  .wave-top-duvidas svg { height: 50px; }
}
</style>