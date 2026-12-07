<script setup lang="ts">
import { withBase } from 'vitepress'

defineProps<{
  /** public 目录下的绝对路径，例如 /images/yolo-world/overview.png */
  src: string
  alt?: string
  /** 可选的图注 */
  caption?: string
}>()
</script>

<template>
  <figure class="post-figure">
    <img :src="withBase(src)" :alt="alt" loading="lazy" />
    <figcaption v-if="caption">{{ caption }}</figcaption>
  </figure>
</template>

<style scoped>
.post-figure {
  margin: 24px 0;
}

.post-figure img {
  display: block;
  width: 100%;
  height: auto;
  margin: 0;
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  background: #fff;
}

.dark .post-figure img {
  background: #fff;
}

.post-figure figcaption {
  margin-top: 8px;
  font-size: 12.5px;
  line-height: 1.6;
  color: var(--vp-c-text-3);
  text-align: center;
}
</style>
