<script setup lang="ts">
// 88x31 buttons: mine first, then friends' sites. Add new ones to this list.
const badges = [
  {
    href: 'https://tejal.tech/',
    src: '/badges/tejal.png',
    alt: 'Tejal: tejal.tech',
  },
  {
    href: 'https://ekmartian.tech/',
    src: 'https://ekmartian.tech/badges/ekmartian.png',
    alt: 'ekMartian: Arnav Kulshreshtha',
  },
];
</script>

<template>
  <div id="badges" class="flex flex-wrap gap-2">
    <a
      v-for="badge in badges"
      :key="badge.href"
      :href="badge.href"
      target="_blank"
      rel="noopener"
    >
      <img
        :src="badge.src"
        :alt="badge.alt"
        :title="badge.alt"
        width="88"
        height="31"
        loading="lazy"
        class="[image-rendering:pixelated]"
      />
    </a>
  </div>
</template>
