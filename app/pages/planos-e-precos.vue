<script setup>
const appUrl = useRuntimeConfig().public.appUrl
usePageSeo({
  title: 'Planos e preços para criar orçamentos | orce.me',
  description:
    'Comece grátis: 20 orçamentos por mês, envio pelo WhatsApp e aprovação do cliente pelo celular. Sem cartão.',
  path: '/planos-e-precos',
})
</script>

<template>
  <section class="wrap section plans-page">
    <GuideBreadcrumbs current="Planos e preços" />
    <h1>Planos e preços.<br /><em>Comece grátis.</em></h1>
    <p class="lead">
      Crie, envie e receba a aprovação dos seus orçamentos sem pagar nada. Se
      precisar de mais, mude de plano dentro do aplicativo.
    </p>
    <article class="offer">
      <div>
        <h2>Grátis</h2>
        <p class="price">R$ 0 <small>por mês, sem cartão</small></p>
        <ul>
          <li>20 orçamentos por mês</li>
          <li>50 itens no catálogo</li>
          <li>Envio pelo WhatsApp e aprovação pelo celular</li>
          <li>Código Pix para o cliente pagar, sem taxa do orce.me</li>
          <li>PDF com o logo e os dados da sua empresa</li>
          <li>10 pedidos por mês ao assistente com IA</li>
          <li>1 pessoa</li>
        </ul>
        <a class="button primary" :href="appUrl"
          >Criar orçamento grátis
          <span class="arrow-dot" aria-hidden="true">→</span></a
        >
      </div>
      <div>
        <h2>Planos pagos</h2>
        <p>
          Orçamentos sem limite, mais itens no catálogo, mais pessoas na equipe,
          as cores da sua marca e documentos sem o selo do orce.me.
        </p>
        <p>
          Confira no aplicativo os valores e limites de cada plano antes de
          contratar.
        </p>
        <NuxtLink to="/ajuda">Tirar dúvidas</NuxtLink>
      </div>
    </article>
  </section>
</template>

<style scoped>
.plans-page {
  max-width: var(--spacing-container-content);
}
h1 {
  font-size: var(--typography-headline-page-font-size);
  line-height: var(--typography-headline-page-line-height);
  letter-spacing: var(--typography-headline-page-letter-spacing);
  font-weight: var(--typography-headline-page-font-weight);
  margin: var(--spacing-3xl) 0 var(--spacing-2xl);
}
.lead {
  max-width: var(--spacing-measure);
  font-size: var(--typography-lead-font-size);
  color: var(--color-on-surface-muted);
  line-height: var(--typography-lead-line-height);
}
.offer {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-4xl);
  margin: var(--spacing-4xl) 0 var(--spacing-2xl);
  padding: var(--spacing-3xl);
  border: 1px solid var(--color-outline);
  border-radius: var(--rounded-lg);
  background: var(--color-surface);
}
.offer h2 {
  font-size: var(--typography-title-lg-font-size);
  font-weight: var(--typography-title-lg-font-weight);
  letter-spacing: var(--typography-title-lg-letter-spacing);
}
.price {
  margin-top: var(--spacing-sm);
  font-size: var(--typography-figure-lg-font-size);
  font-weight: var(--typography-figure-lg-font-weight);
  letter-spacing: var(--typography-figure-lg-letter-spacing);
}
.price small {
  font-size: var(--typography-body-md-font-size);
  font-weight: var(--typography-body-md-font-weight);
  letter-spacing: normal;
  color: var(--color-on-surface-muted);
}
.offer ul {
  margin: var(--spacing-xl) 0 var(--spacing-2xl);
  padding-left: var(--spacing-xl);
  line-height: 2;
  font-size: var(--typography-body-lg-font-size);
}
.offer p:not(.price) {
  margin-top: var(--spacing-lg);
  font-size: var(--typography-body-lg-font-size);
  line-height: var(--typography-body-lg-line-height);
  color: var(--color-on-surface-muted);
}
.offer div > a:not(.button) {
  display: inline-block;
  margin-top: var(--spacing-2xl);
  text-decoration: underline;
  text-underline-offset: 4px;
}
@media (max-width: 760px) {
  h1 {
    font-size: 32px;
  }
  .offer {
    grid-template-columns: 1fr;
    padding: var(--spacing-2xl);
    gap: var(--spacing-xl);
  }
}
</style>
