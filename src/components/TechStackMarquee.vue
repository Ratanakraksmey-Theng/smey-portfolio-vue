<script setup>
const technologies = [
  // Frontend
  { name: 'HTML5', icon: 'devicon-html5-plain colored' },
  { name: 'CSS3', icon: 'devicon-css3-plain colored' },
  { name: 'Bootstrap', icon: 'devicon-bootstrap-plain colored' },
  { name: 'JavaScript', icon: 'devicon-javascript-plain colored' },
  { name: 'Vue.js', image: `${import.meta.env.BASE_URL}icons/vuejs.svg` },

  // Backend
  { name: 'Python', image: `${import.meta.env.BASE_URL}icons/python.svg` },
  { name: 'Node.js', image: `${import.meta.env.BASE_URL}icons/nodejs.svg` },
  { name: 'Express', icon: 'devicon-express-original colored' },
  { name: 'Django', icon: 'devicon-django-plain colored' },
  { name: 'FastAPI', icon: 'devicon-fastapi-plain colored' },

  // Database
  { name: 'PostgreSQL', icon: 'devicon-postgresql-plain colored' },
  { name: 'MySQL', image: `${import.meta.env.BASE_URL}icons/mysql.svg` },

  // Tools
  { name: 'Git', icon: 'devicon-git-plain colored' },
  { name: 'GitHub', icon: 'devicon-github-original colored' },
  { name: 'Postman', icon: 'devicon-postman-plain colored' },
]

const loopedTechnologies = [...technologies, ...technologies]
const baseUrl = import.meta.env.BASE_URL
</script>

<template>
  <section class="tech-section">
    <div class="tech-heading">
      <span class="eyebrow">TOOLS I WORK WITH</span>
      <h2>Technology Stack</h2>
      <p>Technologies I use to build applications.</p>
    </div>

    <div class="tech-marquee" tabindex="0">
      <div class="tech-track">
        <div
  v-for="(tech, index) in loopedTechnologies"
  :key="`${tech.name}-${index}`"
  class="tech-item"
  :aria-hidden="index >= technologies.length"
>
  <img v-if="tech.image" :src="tech.image" :alt="tech.name" class="tech-logo" />
  <i v-else :class="[tech.icon, 'tech-logo']" aria-hidden="true"></i>

  <span class="tech-name">{{ tech.name }}</span>
</div>
      </div>
    </div>

    <p class="tech-hint">Hover to pause · Move away to resume</p>
  </section>
</template>

<style scoped>
.tech-logo {
  font-size: 48px;
  line-height: 1;
}
</style>