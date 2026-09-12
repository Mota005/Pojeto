<script setup>
import { ref } from 'vue'

const form = ref({
  nome: '',
  email: '',
  assunto: '',
  dataFesta: '',
  mensagem: ''
})

const enviado = ref(false)

const enviarFormulario = () => {
  if (form.value.nome && form.value.email && form.value.assunto && form.value.mensagem) {
    enviado.value = true
    setTimeout(() => {
      enviado.value = false
      form.value = { nome: '', email: '', assunto: '', dataFesta: '', mensagem: '' }
    }, 4000)
  }
}
</script>

<template>
  <section id="contacto" class="contacto-section">
    <!-- ONDA NO TOPO -->
    <div class="wave-top-contacto">
      <svg viewBox="0 0 1440 120" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
        <path d="M0,32L60,42.7C120,53,240,75,360,80C480,85,600,75,720,64C840,53,960,43,1080,48C1200,53,1320,75,1380,85.3L1440,96L1440,120L1380,120C1320,120,1200,120,1080,120C960,120,840,120,720,120C600,120,480,120,360,120C240,120,120,120,60,120L0,120Z" fill="#ffffff"/>
      </svg>
    </div>

    <div class="contacto-container">
      <!-- Cabeçalho -->
      <div class="contacto-header">
        <span class="contacto-badge">Fala Connosco</span>
        <h2 class="contacto-title">Entra em Contacto</h2>
        <p class="contacto-subtitle">Cada história começa com uma ideia. Deixa-nos a tua mensagem e descobre como podemos transformar o teu momento numa experiência única.</p>
      </div>

      <div class="contacto-grid">
        <!-- Cartão da Esquerda (Informações de Contacto) -->
        <div class="info-card">
          <div>
            <h3>Vamos criar magia juntos!</h3>
            <p class="info-desc">Ficou com alguma dúvida? Envie-nos uma mensagem, sem qualquer compromisso. As nossas fadas estarão prontas para ajudar! ✨🧚‍♀️</p>

            <div class="info-list">
              <!-- Item 1: Zona de Atuação -->
              <div class="info-item">
                <div class="item-icon">
                  <svg class="info-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z"/>
                    <circle cx="12" cy="10" r="3"/>
                  </svg>
                </div>
                <div>
                  <strong>Zona de Atuação</strong>
                  <p>O nosso Reino fica no Norte, mas vamos até onde a magia nos chamar! <br><small>(Deslocações sob consulta)</small></p>
                </div>
              </div>

              <!-- Item 2: Email -->
              <div class="info-item">
                <div class="item-icon">
                  <svg class="info-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <rect width="20" height="16" x="2" y="4" rx="2"/>
                    <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/>
                  </svg>
                </div>
                <div>
                  <strong>Email</strong>
                  <p><a href="mailto:contacto.pfada@gmail.com" class="info-link">contacto.pfada@gmail.com</a></p>
                </div>
              </div>

              <!-- Item 3: Instagram -->
              <div class="info-item">
                <div class="item-icon">
                  <svg class="info-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <rect width="20" height="20" x="2" y="2" rx="5" ry="5"/>
                    <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/>
                    <line x1="17.5" x2="17.51" y1="6.5" y2="6.5"/>
                  </svg>
                </div>
                <div>
                  <strong>Instagram</strong>
                  <p><a href="https://instagram.com/podefadanimacao" target="_blank" rel="noopener" class="info-link">@podefadanimacao</a></p>
                </div>
              </div>
            </div>
          </div>

          <div class="info-social-box">
            <p>Acompanha o nosso dia a dia e os bastidores das festas!</p>
          </div>
        </div>

        <!-- Cartão da Direita (Formulário) -->
        <div class="form-card">
          <form @submit.prevent="enviarFormulario" class="fada-form">
            <div class="form-group">
              <label for="nome">O teu nome *</label>
              <input type="text" id="nome" v-model="form.nome" placeholder="Ex: Maria Silva" required />
            </div>

            <div class="form-group">
              <label for="email">O teu e-mail *</label>
              <input type="email" id="email" v-model="form.email" placeholder="maria@email.com" required />
            </div>

            <div class="form-group">
              <label for="assunto">Assunto *</label>
              <input type="text" id="assunto" v-model="form.assunto" placeholder="Ex: Pedido de Orçamento / Informações" required />
            </div>

            <div class="form-group">
              <label for="data">Data prevista do evento <span class="optional-tag">(Opcional)</span></label>
              <input type="date" id="data" v-model="form.dataFesta" />
            </div>

            <div class="form-group">
              <label for="mensagem">Mensagem *</label>
              <textarea id="mensagem" v-model="form.mensagem" rows="4" placeholder="Escreve aqui a tua mensagem..." required></textarea>
            </div>

            <button type="submit" class="btn-submit">Enviar Mensagem</button>

            <transition name="fade">
              <div v-if="enviado" class="success-msg">
                ✨ Mensagem enviada com sucesso! Responderemos em breve.
              </div>
            </transition>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contacto-section {
  background-color: #ffffff;
  padding: 120px 24px 80px 24px;
  position: relative;
  z-index: 5;
}

.wave-top-contacto {
  position: absolute;
  top: -80px;
  left: 0;
  width: 100%;
  line-height: 0;
  z-index: 6;
}

.wave-top-contacto svg {
  width: 100%;
  height: 80px;
  display: block;
}

.contacto-container {
  max-width: 1000px;
  margin: 0 auto;
}

.contacto-header {
  text-align: center;
  margin-bottom: 60px;
}

.contacto-badge {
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

.contacto-title {
  font-size: 2.8rem;
  color: #2c3e50;
  font-weight: 800;
  margin-bottom: 8px;
}

.contacto-subtitle {
  font-size: 1.1rem;
  color: #7f8c8d;
  max-width: 700px;
  margin: 0 auto;
}

.contacto-grid {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 40px;
}

/* CARTÃO DE INFORMAÇÕES (ESQUERDA) */
.info-card {
  background: #faf6ff;
  padding: 40px;
  border-radius: 24px;
  border: 1px solid rgba(168, 127, 255, 0.12);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.info-card h3 {
  font-size: 1.5rem;
  color: #2c3e50;
  font-weight: 800;
  margin-bottom: 10px;
}

.info-desc {
  color: #7f8c8d;
  line-height: 1.6;
  margin-bottom: 30px;
}

.info-list {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.info-item {
  display: flex;
  align-items: flex-start;
  gap: 16px;
}

/* ESTILOS DOS ÍCONES VETORIAIS (SVG) */
.item-icon {
  background: #ffffff;
  width: 46px;
  height: 46px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 12px rgba(168, 127, 255, 0.15);
  flex-shrink: 0;
}

.info-svg {
  width: 22px;
  height: 22px;
  color: #a87fff;
}

.info-item strong {
  display: block;
  color: #2c3e50;
  font-size: 0.95rem;
  font-weight: 700;
}

.info-item p {
  color: #606f7b;
  font-size: 0.9rem;
  margin: 2px 0 0 0;
  line-height: 1.4;
}

.info-item small {
  color: #95a5a6;
  font-size: 0.8rem;
}

.info-link {
  color: #a87fff;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.2s ease;
}

.info-link:hover {
  text-decoration: underline;
  color: #8a53ff;
}

.info-social-box {
  margin-top: 30px;
  padding-top: 20px;
  border-top: 1px dashed rgba(168, 127, 255, 0.2);
  color: #a87fff;
  font-size: 0.88rem;
  font-weight: 600;
}

/* CARTÃO DO FORMULÁRIO (DIREITA) */
.form-card {
  background: #ffffff;
  padding: 40px;
  border-radius: 24px;
  box-shadow: 0 15px 35px rgba(153, 126, 189, 0.08);
  border: 1px solid #e8dbff;
}

.fada-form {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group label {
  font-size: 0.9rem;
  font-weight: 700;
  color: #2c3e50;
}

.optional-tag {
  font-weight: 400;
  font-size: 0.8rem;
  color: #95a5a6;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 14px 18px;
  border-radius: 12px;
  border: 1.5px solid #f0e6ff;
  background: #faf8ff;
  font-size: 0.95rem;
  color: #2c3e50;
  outline: none;
  transition: all 0.3s ease;
  font-family: inherit;
}

.form-group input:focus,
.form-group textarea:focus {
  border-color: #a87fff;
  background: #ffffff;
  box-shadow: 0 0 0 4px rgba(168, 127, 255, 0.1);
}

.btn-submit {
  background: linear-gradient(135deg, #a87fff 0%, #8a53ff 100%);
  color: #ffffff;
  border: none;
  padding: 16px;
  border-radius: 50px;
  font-weight: 800;
  font-size: 1rem;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(168, 127, 255, 0.3);
  transition: all 0.3s ease;
  margin-top: 10px;
}

.btn-submit:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 25px rgba(168, 127, 255, 0.4);
}

.success-msg {
  background: #e8f8f0;
  color: #1e7e48;
  padding: 12px 16px;
  border-radius: 12px;
  font-size: 0.9rem;
  font-weight: 700;
  text-align: center;
}

/* RESPONSIVIDADE */
@media (max-width: 768px) {
  .contacto-grid { grid-template-columns: 1fr; }
  .contacto-title { font-size: 2.2rem; }
  .info-card, .form-card { padding: 30px 20px; }
}
</style>