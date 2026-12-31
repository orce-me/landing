<template>
  <figure class="quote-gallery" data-nosnippet>
    <div class="gallery-stage">
      <div class="gallery-rail">
        <img
          class="screen"
          src="/screens/quote-approved.webp"
          width="2560"
          height="1600"
          decoding="async"
          alt="Orçamento nº 15 no orce.me, com o aviso de que o cliente aprovou pelo link, os dados de Juliana Martins, três itens e total de R$ 3.577,00."
        />
      </div>
    </div>
    <div class="client-phone">
      <img
        src="/screens/client-page.webp"
        width="780"
        height="1688"
        fetchpriority="high"
        decoding="async"
        alt="Orçamento da Casa Clara no celular da cliente: uma mesa, quatro cadeiras e entrega por R$ 3.577,00, com os botões Recusar e Aprovar orçamento."
      />
    </div>
  </figure>
</template>

<style scoped>
.quote-gallery {
  position: relative;
  margin: 0;
  min-width: 0;
  /* The phone hangs below the product frame. */
  padding-bottom: 72px;
}
/* The product frame around a real screen of the app. */
.gallery-stage {
  position: relative;
  padding: var(--spacing-sm);
  border-radius: var(--rounded-xl);
  border: 1px solid var(--color-outline);
  background: color-mix(in srgb, var(--color-surface-raised) 70%, transparent);
  box-shadow: var(--shadow-floating);
}
.gallery-rail {
  overflow: hidden;
  border-radius: var(--rounded-lg);
  border: 1px solid var(--color-outline);
  background: var(--color-surface-raised);
}
.gallery-rail,
.client-phone {
  animation: quotation-layouts 4s ease-in-out forwards;
}
.screen,
.client-phone img {
  display: block;
  width: 100%;
  height: auto;
}
.client-phone {
  position: absolute;
  right: -2%;
  bottom: 0;
  width: 34%;
  max-width: 290px;
  overflow: hidden;
  border: 5px solid #16171c;
  border-radius: 14% / 7%;
  background: var(--color-surface-raised);
  box-shadow: var(--shadow-floating);
}
:global([data-theme='dark'] .client-phone) {
  border-color: var(--color-outline);
}
@keyframes quotation-layouts {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  15% {
    opacity: 1;
    transform: none;
  }
  to {
    opacity: 1;
    transform: none;
  }
}
/* A desktop screen is unreadable on a phone, so only the client's page stays. */
@media (max-width: 760px) {
  .quote-gallery {
    padding-bottom: 0;
  }
  .gallery-stage {
    display: none;
  }
  .client-phone {
    position: static;
    width: min(290px, 84%);
    max-width: none;
    margin: 0 auto;
    animation: none;
  }
}
@media (prefers-reduced-motion: reduce) {
  .gallery-rail,
  .client-phone {
    animation: none;
  }
}
</style>
