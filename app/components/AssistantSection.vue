<template>
  <section class="assistant" id="assistente" aria-labelledby="assistant-title">
    <div class="wrap section">
      <h2 id="assistant-title" v-reveal>
        Cole o pedido do cliente.<br /><em>A IA monta o rascunho.</em>
      </h2>
      <div class="assistant-card">
        <ul class="assistant-points">
          <li>
            <h3>Comece por texto ou áudio.</h3>
            <p>
              Cole a conversa ou grave um áudio. O assistente encontra o cliente
              e busca os itens no seu catálogo.
            </p>
          </li>
          <li>
            <h3>Ajuste em uma frase.</h3>
            <p>
              Peça para mudar a quantidade ou incluir a entrega e confira o novo
              total.
            </p>
          </li>
          <li>
            <h3>Você revisa antes de enviar.</h3>
            <p>O orçamento fica em rascunho até você conferir e enviar.</p>
          </li>
        </ul>
        <div class="demo" data-nosnippet v-reveal>
          <p class="request">
            Oi, aqui é a Juliana Martins. Quanto fica uma mesa de jantar com
            quatro cadeiras? Inclui a entrega, por favor.
          </p>
          <ol class="progress">
            <li>Cliente: Juliana Martins</li>
            <li>Encontrei os três itens no catálogo.</li>
          </ol>
          <ProductScreen
            name="assistant"
            :size="[1082, 412]"
            :phone-size="[716, 436]"
            alt="Rascunho para Juliana Martins: uma mesa de jantar, quatro cadeiras e entrega. Total de R$ 3.577,00."
          />
          <p class="ready">Rascunho pronto para revisar.</p>
        </div>
      </div>
      <p class="illustration-note">Demonstração com dados de exemplo.</p>
    </div>
  </section>
</template>

<style scoped>
.section {
  padding-block: 0;
}
.assistant h2 {
  text-align: center;
}
.assistant-card {
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  margin-top: var(--spacing-4xl);
  overflow: hidden;
  border-radius: var(--rounded-xl);
  background: var(--color-primary-soft);
}
.assistant-points {
  display: grid;
  gap: var(--spacing-3xl);
  margin: 0;
  padding: var(--spacing-5xl);
  list-style: none;
}
.assistant-points h3 {
  margin: 0 0 var(--spacing-xs);
  font-size: var(--typography-title-lg-font-size);
  font-weight: var(--typography-title-md-font-weight);
  line-height: var(--typography-title-md-line-height);
}
.assistant-points p {
  font-size: var(--typography-body-md-font-size);
  line-height: var(--typography-body-md-line-height);
  color: var(--color-on-surface-muted);
}
.demo {
  padding: var(--spacing-3xl);
  margin: var(--spacing-3xl) var(--spacing-3xl) var(--spacing-3xl) 0;
  background: var(--color-surface-raised);
  border-radius: var(--rounded-lg);
  box-shadow: var(--shadow-raised);
  font-size: var(--typography-body-md-font-size);
  line-height: var(--typography-body-md-line-height);
}
.request {
  padding: var(--spacing-lg);
  border-radius: var(--rounded-lg) var(--rounded-lg) 0 var(--rounded-lg);
  background: var(--color-primary-soft);
  color: var(--color-on-primary-soft);
}
.progress {
  list-style: none;
  margin: var(--spacing-xl) 0;
  padding: 0;
}
.progress li {
  display: flex;
  gap: var(--spacing-sm);
  margin-block: var(--spacing-xs);
}
.progress li::before {
  content: '✓';
  color: var(--color-primary);
}
.shot {
  border: 0;
  border-radius: var(--rounded-md);
  box-shadow: none;
}
.ready {
  margin-top: var(--spacing-lg);
  color: var(--color-primary);
  font-weight: 600;
}
.is-revealed .progress li,
.is-revealed .ready {
  animation: appear 0.35s var(--ease-soft) 1s backwards;
}
.is-revealed .progress li + li {
  animation-delay: 1.7s;
}
.is-revealed .shot {
  animation: assemble 2s steps(5, end) 1.8s backwards;
}
.is-revealed .ready {
  animation-delay: 3.9s;
}
@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(6px);
  }
}
@keyframes assemble {
  from {
    clip-path: inset(0 0 100%);
  }
  to {
    clip-path: inset(0);
  }
}
.illustration-note {
  text-align: right;
  margin-top: var(--spacing-lg);
  font-size: var(--typography-label-sm-font-size);
  color: var(--color-on-surface-muted);
}
@media (max-width: 1050px) {
  .assistant-card {
    grid-template-columns: 1fr;
  }
  .assistant-points {
    grid-template-columns: repeat(3, 1fr);
  }
  .demo {
    margin: 0 auto var(--spacing-3xl);
    width: min(600px, 100% - 2 * var(--spacing-3xl));
  }
}
@media (max-width: 760px) {
  .assistant-points {
    grid-template-columns: 1fr;
    gap: var(--spacing-xl);
    padding: var(--spacing-2xl);
  }
  .demo {
    width: calc(100% - 2 * var(--spacing-md));
    margin-bottom: var(--spacing-md);
    padding: var(--spacing-lg);
  }
}
</style>
