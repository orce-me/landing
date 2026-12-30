<script setup>
// A real screen of the app, in public/screens. A phone gets the screen of a
// phone, because a desktop screen is unreadable there.
defineProps({
  name: { type: String, required: true },
  alt: { type: String, required: true },
  size: { type: Array, required: true },
  phoneSize: { type: Array, default: null },
})
</script>

<template>
  <div class="shot" data-nosnippet>
    <picture>
      <source
        v-if="phoneSize"
        media="(max-width: 760px)"
        :srcset="`/screens/${name}-phone.webp`"
        :width="phoneSize[0]"
        :height="phoneSize[1]"
      />
      <img
        :src="`/screens/${name}.webp`"
        :width="size[0]"
        :height="size[1]"
        :alt="alt"
        loading="lazy"
        decoding="async"
      />
    </picture>
  </div>
</template>

<style scoped>
/* The screen enters from the right and is cut by the edges of its card. */
.shot {
  overflow: hidden;
  border: 1px solid var(--color-outline);
  border-right: 0;
  border-bottom: 0;
  border-top-left-radius: var(--rounded-lg);
  background: var(--color-surface-raised);
  box-shadow: var(--shadow-raised);
  transition: transform 0.4s var(--ease-soft);
}
.shot img {
  display: block;
  width: 100%;
  height: auto;
}
</style>
