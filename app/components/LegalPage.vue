<script setup>
defineProps({ title: { type: String, required: true } })
</script>

<template>
  <article class="legal wrap">
    <GuideBreadcrumbs :current="title" />
    <h1>{{ title }}</h1>
    <p>Em vigor desde {{ legalPagesDate }}.</p>
    <slot />
  </article>
</template>

<style>
.legal {
  max-width: var(--spacing-container-content);
  padding-top: 45px;
  padding-bottom: 90px;
}
.legal h1 {
  margin: 32px 0 12px;
  font-size: var(--typography-headline-page-font-size);
  font-weight: var(--typography-headline-page-font-weight);
  line-height: var(--typography-headline-page-line-height);
  letter-spacing: var(--typography-headline-page-letter-spacing);
}
.legal h2 {
  margin: 45px 0 15px;
  font-size: var(--typography-title-lg-font-size);
  font-weight: var(--typography-title-lg-font-weight);
  letter-spacing: var(--typography-title-lg-letter-spacing);
}
.legal p,
.legal li,
.legal dd {
  max-width: var(--spacing-measure);
  font-size: var(--typography-body-lg-font-size);
  line-height: var(--typography-body-lg-line-height);
  color: var(--color-on-surface-muted);
  overflow-wrap: anywhere;
}
.legal p {
  margin: 12px 0;
}
.legal ul {
  padding-left: 24px;
}
.legal li {
  margin-bottom: 10px;
}
.legal dt {
  margin-top: 20px;
  font-size: var(--typography-body-lg-font-size);
  font-weight: 600;
}
.legal dd {
  margin: 4px 0 0;
}
.legal a {
  text-decoration: underline;
  text-underline-offset: 4px;
}
@media (max-width: 760px) {
  .legal {
    padding-top: 25px;
  }
  .legal h1 {
    font-size: 32px;
  }
}
</style>
