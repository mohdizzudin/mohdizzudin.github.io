<script setup>
defineProps({
  featured: { type: Array, required: true },
  othersLabel: { type: String, required: true },
})
</script>

<template>
  <section class="resume-section p-3 p-lg-5 d-flex flex-column" id="projects">
    <div class="my-auto">
      <h2 class="mb-5">Projects</h2>

      <ul class="fa-ul mb-4 projects-featured">
        <li v-for="(project, index) in featured" :key="`${project.title}-${index}`">
          <i class="fa-li fa fa-archive"></i>
          <span class="project-title">{{ project.title }}</span>
        </li>
      </ul>

      <div class="subheading mb-2">Others</div>
      <p class="projects-others mb-0">{{ othersLabel }}</p>
    </div>
  </section>
</template>

<style scoped>
.projects-featured .project-title {
  font-size: 1.75rem;
  font-weight: 600;
  color: #343a40;
}

.projects-others {
  color: #868e96;
  letter-spacing: 0.12em;
}
</style>
