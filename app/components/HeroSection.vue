<script setup>
const appUrl = useRuntimeConfig().public.appUrl
</script>

<template>
  <section class="hero wrap" aria-labelledby="hero-title">
    <div class="hero-copy">
      <h1 id="hero-title">
        Envie o orçamento pelo WhatsApp.<br />
        <em>O cliente aprova no&nbsp;celular.</em>
      </h1>
      <p>
        Monte a proposta com a sua marca no celular ou no computador. Veja quem
        abriu, acompanhe a aprovação e receba no Pix.
      </p>
      <div class="hero-actions">
        <a class="button primary" :href="appUrl"
          >Criar orçamento grátis
          <span class="arrow-dot" aria-hidden="true">→</span></a
        >
        <a class="arrow-link see-how" href="#como-funciona"
          >Ver como funciona <span aria-hidden="true">↓</span></a
        >
      </div>
      <small class="hero-note">20 orçamentos grátis por mês. Sem cartão.</small>
    </div>
    <div class="hero-product">
      <QuoteDemo />
    </div>
  </section>
</template>

<style scoped>
.hero {
  display: grid;
  grid-template-columns: 45% 1fr;
  gap: var(--spacing-4xl);
  align-items: center;
  padding-top: var(--spacing-5xl);
}
.hero-copy {
  animation: fade-up 0.8s var(--ease-soft) both;
}
h1 {
  margin: 0;
  font-size: min(5.1vw, 62px);
  font-weight: 620;
  letter-spacing: -0.05em;
  line-height: 1.04;
  text-wrap: balance;
}
.hero-copy > p {
  max-width: 435px;
  margin-top: var(--spacing-2xl);
  font-size: var(--typography-lead-font-size);
  line-height: var(--typography-lead-line-height);
  color: var(--color-on-surface-muted);
}
.hero-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--spacing-lg) var(--spacing-2xl);
  margin-top: var(--spacing-3xl);
}
.hero-note {
  display: block;
  margin-top: var(--spacing-lg);
  font-size: var(--typography-body-sm-font-size);
  color: var(--color-on-surface-muted);
}
.see-how {
  font-size: var(--typography-label-lg-font-size);
  font-weight: var(--typography-label-lg-font-weight);
}
.see-how:hover span {
  transform: translateY(3px);
}
.hero-product {
  min-width: 0;
  padding: 14% 6% 6%;
  border-radius: var(--rounded-xl);
  background:
    radial-gradient(
      circle at 78% 25%,
      var(--color-tertiary) 0 16%,
      transparent 16.2%
    ),
    repeating-radial-gradient(
      circle at 78% 25%,
      transparent 0 32px,
      #ffffff1a 33px,
      transparent 34px
    ),
    var(--color-on-primary-soft);
}
:global([data-theme='dark'] .hero-product) {
  background-color: var(--color-primary-soft);
}
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
}
@media (max-width: 960px) {
  .hero {
    grid-template-columns: 1fr;
    max-width: 760px;
  }
  .hero-copy {
    text-align: center;
  }
  .hero-copy > p {
    margin-inline: auto;
  }
  .hero-actions {
    justify-content: center;
  }
}
@media (max-width: 760px) {
  .hero {
    padding-top: var(--spacing-3xl);
    gap: var(--spacing-3xl);
  }
  .hero-copy {
    text-align: left;
  }
  h1 {
    font-size: clamp(38px, 10.8vw, 52px);
  }
  .hero-copy > p {
    margin-left: 0;
    font-size: var(--typography-body-lg-font-size);
  }
  .hero-actions {
    justify-content: flex-start;
  }
  .see-how {
    display: none;
  }
  .button {
    width: 100%;
  }
  .hero-note {
    text-align: center;
  }
}
@media (max-width: 380px) {
  h1 {
    font-size: 34px;
  }
}
</style>
