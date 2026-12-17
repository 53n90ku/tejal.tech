<script setup lang="ts">
// 88x31 buttons of friends' sites. Add new ones to this list.
const friends = [
  {
    href: 'https://ekmartian.tech/',
    src: 'https://ekmartian.tech/badges/ekmartian.png',
    alt: 'ekMartian: Arnav Kulshreshtha',
  },
];
</script>

<template>
  <section id="friends" class="flex flex-col gap-2">
    <SectionTitle>Friends</SectionTitle>

    <div class="mt-2 flex flex-wrap gap-2">
      <a
        v-for="friend in friends"
        :key="friend.href"
        :href="friend.href"
        target="_blank"
        rel="noopener"
      >
        <img
          :src="friend.src"
          :alt="friend.alt"
          :title="friend.alt"
          width="88"
          height="31"
          loading="lazy"
          class="[image-rendering:pixelated]"
        />
      </a>
    </div>
  </section>
</template>
