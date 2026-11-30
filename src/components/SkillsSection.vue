<script setup>
import SkillIcon from './SkillIcon.vue'

defineProps({
  featured: { type: Array, required: true },
  others: { type: Array, required: true },
})
</script>

<template>
  <section class="resume-section p-3 p-lg-5 d-flex flex-column" id="skills">
    <div class="my-auto">
      <h2 class="mb-5">Skills</h2>

      <ul class="list-inline list-icons skills-featured mb-4">
        <SkillIcon v-for="(icon, index) in featured" :key="`featured-${icon}-${index}`" :icon="icon" />
      </ul>

      <div class="subheading mb-2">Others</div>
      <ul class="list-inline list-icons skills-others mb-0">
        <SkillIcon v-for="(icon, index) in others" :key="`other-${icon}-${index}`" :icon="icon" />
      </ul>
    </div>
  </section>
</template>

<style scoped>
.skills-featured {
  font-size: 4.5rem;
}

.skills-others {
  font-size: 1.5rem;
  line-height: 1.2;
}
</style>
