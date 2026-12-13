<script setup lang="ts">
const { lang, t } = useLang()
useHead({ htmlAttrs: { lang: () => lang.value, dir: () => t.value.dir } })
</script>
<template>
  <SiteHeader />
  <main>
    <HeroServices />
    <WorksAbout />
  </main>
  <SiteFooter />
</template>
