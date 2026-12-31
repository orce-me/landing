<template>
  <section class="workflow wrap section" id="como-funciona">
    <h2 v-reveal>Do catálogo à aprovação, <em>em três etapas.</em></h2>
    <ol class="steps">
      <li class="step" v-reveal="0">
        <span class="step-number" aria-hidden="true">1</span>
        <h3>Monte seu catálogo.</h3>
        <p>
          Cadastre produtos e serviços ou importe uma planilha. Descrições e
          preços prontos para usar de novo.
        </p>
        <div class="snippet" aria-hidden="true">
          <div><span>Mesa de jantar</span><b>R$ 1.899,00</b></div>
          <div><span>Cadeira</span><b>R$ 395,00</b></div>
          <div><span>Entrega</span><b>R$ 98,00</b></div>
        </div>
      </li>
      <li class="step" v-reveal="1">
        <span class="step-number" aria-hidden="true">2</span>
        <h3>Prepare a proposta.</h3>
        <p>
          Escolha o cliente, adicione os itens e ajuste quantidades e descontos.
          Confira cada detalhe antes de enviar.
        </p>
        <div class="snippet" aria-hidden="true">
          <div><span>Juliana Martins</span><small>3 itens</small></div>
          <div><span>1 mesa, 4 cadeiras e entrega</span></div>
          <div class="snippet-total"><span>Total</span><b>R$ 3.577,00</b></div>
        </div>
      </li>
      <li class="step" v-reveal="2">
        <span class="step-number" aria-hidden="true">3</span>
        <h3>Envie pelo WhatsApp.</h3>
        <p>
          A mensagem sai pronta, com o link. O cliente confere no celular,
          aprova sem criar conta e já pode pagar no Pix.
        </p>
        <div class="snippet" aria-hidden="true">
          <div>
            <span class="file"><i></i>Orçamento nº 15</span
            ><span class="chip">Aprovado</span>
          </div>
        </div>
      </li>
    </ol>
  </section>
</template>

<style scoped>
.workflow h2 {
  text-align: center;
}
.steps {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--spacing-xl);
  margin: var(--spacing-4xl) 0 0;
  padding: 0;
  list-style: none;
}
.step {
  display: flex;
  flex-direction: column;
  padding: var(--spacing-3xl);
  border-radius: var(--rounded-xl);
}
.step {
  background: var(--color-surface);
}
.step-number {
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  border-radius: var(--rounded-full);
  background: var(--color-primary);
  color: var(--color-on-primary);
  font-size: var(--typography-label-md-font-size);
  font-weight: var(--typography-label-md-font-weight);
}
.step h3 {
  font-size: var(--typography-title-lg-font-size);
  font-weight: var(--typography-title-lg-font-weight);
  letter-spacing: var(--typography-title-lg-letter-spacing);
  line-height: var(--typography-title-lg-line-height);
  margin: var(--spacing-2xl) 0 var(--spacing-sm);
}
.step p {
  font-size: var(--typography-body-md-font-size);
  line-height: var(--typography-body-md-line-height);
  color: var(--color-on-surface-muted);
}
.snippet {
  margin-top: auto;
  padding: var(--spacing-md) var(--spacing-lg);
  background: var(--color-surface-raised);
  border-radius: var(--rounded-md);
  box-shadow: var(--shadow-raised);
  color: var(--color-on-surface);
  font-size: var(--typography-body-sm-font-size);
  font-variant-numeric: tabular-nums;
}
.step p {
  margin-bottom: var(--spacing-2xl);
}
.snippet > div {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--spacing-md);
  padding: 6px 0;
}
.snippet > div + div {
  border-top: 1px solid var(--color-outline);
}
.snippet b {
  font-weight: 600;
  white-space: nowrap;
}
.snippet small {
  font-size: var(--typography-label-sm-font-size);
  color: var(--color-on-surface-muted);
}
.snippet-total b {
  font-size: var(--typography-figure-font-size);
  font-weight: var(--typography-figure-font-weight);
  letter-spacing: var(--typography-figure-letter-spacing);
}
.file {
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-sm);
  font-weight: 500;
}
.file i {
  width: 18px;
  height: 22px;
  border-radius: 3px;
  background: var(--color-primary);
}
.chip {
  padding: 2px var(--spacing-md);
  border-radius: var(--rounded-full);
  background: var(--color-status-accepted);
  color: var(--color-on-status-accepted);
  font-size: var(--typography-label-sm-font-size);
  font-weight: 600;
}
@media (max-width: 1050px) {
  .steps {
    grid-template-columns: 1fr;
  }
  .step p {
    max-width: 520px;
  }
}
@media (max-width: 760px) {
  .workflow h2 {
    text-align: left;
  }
  .step {
    padding: var(--spacing-2xl);
  }
}
</style>
