<template>
  <section class="features" id="recursos" aria-labelledby="features-title">
    <div class="wrap section">
      <div class="feature-heading" v-reveal>
        <h2 id="features-title">
          Do item cadastrado<br /><em>ao Pix na sua conta.</em>
        </h2>
      </div>
      <div class="feature-grid">
        <article class="feature-card" v-reveal="0">
          <div class="feature-copy">
            <h3>Reutilize itens do catálogo.</h3>
            <p>
              Guarde descrições, fotos e preços. Importe a planilha que você já
              tem, do Excel ou em CSV.
            </p>
          </div>
          <ProductScreen
            name="catalog"
            :size="[1304, 940]"
            :phone-size="[780, 1120]"
            alt="Lista de produtos do orce.me: aquecedores, bomba, chaminé e instalação, cada um com o seu preço."
          />
        </article>
        <article class="feature-card" v-reveal="1">
          <div class="feature-copy">
            <h3>Receba no Pix, direto na sua conta.</h3>
            <p>
              Depois de aprovar, o cliente copia o código com o valor certo e
              paga no app do banco. O orce.me não cobra taxa.
            </p>
          </div>
          <ProductScreen
            class="pix"
            name="pix"
            :size="[780, 980]"
            alt="Página que o cliente vê depois de aprovar: o aviso de orçamento aprovado, R$ 3.398,15 à vista com 5% de desconto e o botão Copiar código Pix."
          />
        </article>
        <article class="feature-card feature-wide" v-reveal>
          <div class="feature-copy">
            <h3>Saiba quem chamar hoje.</h3>
            <p>
              A tela inicial mostra quem aprovou, quem abriu e não respondeu e o
              que vence amanhã. Um toque abre o WhatsApp com a mensagem pronta.
            </p>
          </div>
          <ProductScreen
            name="home"
            :size="[1764, 1240]"
            :phone-size="[780, 1400]"
            alt="Tela inicial do orce.me: R$ 36.506,00 aguardando resposta, R$ 25.514,00 aprovados em dezembro e quatro clientes que precisam de retorno, cada um com o botão de chamar no WhatsApp."
          />
        </article>
        <article class="feature-card feature-wide" v-reveal>
          <div class="feature-copy">
            <h3>Monte o PDF do seu jeito.</h3>
            <p>
              Escolha o modelo e a cor, ou peça a mudança em uma frase. No
              Canvas, arraste textos e formas pela folha. A prévia sai igual ao
              PDF.
            </p>
          </div>
          <ProductScreen
            name="visual"
            :size="[1804, 1280]"
            :phone-size="[780, 1480]"
            alt="Visual do orçamento no orce.me: a caixa O que muda no visual?, o logo, sete cores e três modelos, ao lado da folha do orçamento com o logo da Sol & Água Aquecedores."
          />
        </article>
      </div>
      <p class="illustration-note">Telas do orce.me com dados de exemplo.</p>
    </div>
  </section>
</template>

<style scoped>
.feature-heading h2 {
  margin-bottom: 0;
  text-align: center;
}
.feature-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-2xl);
  margin-top: var(--spacing-4xl);
}
.feature-card {
  display: flex;
  flex-direction: column;
  min-width: 0;
  overflow: hidden;
  border-radius: var(--rounded-xl);
  background: var(--color-surface);
}
.feature-copy {
  padding: var(--spacing-3xl);
}
.feature-card:has(.pix) {
  background: var(--color-tertiary-soft);
}
.feature-copy h3 {
  margin: 0 0 var(--spacing-md);
  max-width: 350px;
  font-size: var(--typography-title-lg-font-size);
  letter-spacing: var(--typography-title-lg-letter-spacing);
  line-height: var(--typography-title-lg-line-height);
}
.feature-copy p {
  max-width: 390px;
  font-size: var(--typography-body-md-font-size);
  line-height: var(--typography-body-md-line-height);
  color: var(--color-on-surface-muted);
}
.shot {
  margin: auto 0 0 var(--spacing-3xl);
}
/* A phone screen, so both of its sides show. */
.shot.pix {
  align-self: center;
  width: min(330px, 100% - 2 * var(--spacing-2xl));
  margin: auto 0 0;
  border-right: 1px solid var(--color-outline);
  border-top-right-radius: var(--rounded-lg);
}
.feature-card:hover .shot {
  transform: translateY(-6px);
}
.feature-wide {
  grid-column: 1 / -1;
  display: grid;
  grid-template-columns: 0.8fr 1.2fr;
  align-items: center;
}
.feature-wide:last-child {
  background: var(--color-primary-soft);
}
.feature-wide .shot {
  margin: var(--spacing-3xl) 0 0;
  max-height: 420px;
}
.illustration-note {
  text-align: right;
  margin-top: var(--spacing-lg);
  font-size: var(--typography-label-sm-font-size);
  color: var(--color-on-surface-muted);
}
@media (max-width: 760px) {
  .feature-grid,
  .feature-wide {
    grid-template-columns: 1fr;
  }
  .feature-copy {
    padding: var(--spacing-2xl);
  }
  .shot {
    margin-left: var(--spacing-2xl);
  }
  .feature-wide .shot {
    margin: 0 0 0 var(--spacing-2xl);
    max-height: 440px;
  }
}
</style>
