
<script setup>
import { ref } from 'vue'

import {
  Github,
  Instagram,
  Linkedin,
  ArrowUpRight,
  ArrowDown,
  Mail,
  X,
  Menu,
  Wallet,
} from 'lucide-vue-next'

import TechStackMarquee from './components/TechStackMarquee.vue'
import Snow from './components/snow.vue'

const menuOpen = ref(false)
const BASE_URL = import.meta.env.BASE_URL

const closeMenu = () => {
  menuOpen.value = false
}

const projects = [
  {
    name: 'ARGIS Corporate Website',
    description:
      'A responsive corporate website for an IT solutions company, featuring company information, services, values, and contact information.',
    image: `${BASE_URL}images/ARGIS Corporate Website Showcase.png`,
    tags: ['HTML', 'Bootstrap', 'JavaScript'],
    liveUrl: 'https://ratanakraksmey-theng.github.io/University_Assignment/',
    githubUrl: '',
  },
  {
    name: 'Daily Finance',
    description:
      'A personal finance dashboard for tracking income, expenses, balances, and reports.',
    image: '',
    tags: ['Vue', 'Node.js', 'Express', 'MySQL'],
    status: 'Completed · Live',
    liveUrl: 'https://daily-finance-nine.vercel.app/login',
    githubUrl: '',
  },
  {
    name: 'HIKKO Inventory + POS',
    description:
      'An inventory and point-of-sale system for managing products, tracking stock, processing sales, and handling payments and receipts.',
    image: `${'${BASE_URL}'}images/hikko-logo.svg`,
    logo: true,
    tags: ['Vue', 'Node.js', 'Express', 'SQL Server'],
    status: 'In Progress',
    liveUrl: '',
    githubUrl: '',
  },
  {
    name: 'Gemi_AI',
    description:
      'An AI-powered Telegram assistant integrated with Google Gemini API, built with Python and FastAPI.',
    image: `${BASE_URL}images/photo_2026-12-06_16-01-06.jpg`,
    tags: ['Python', 'FastAPI', 'Google Gemini API', 'Telegram Bot API'],
    liveUrl: 'https://t.me/SmeyLegend_bot',
    githubUrl: '',
  },
]
</script>

<template>
  <!-- HEADER -->
  <Snow />
  <header class="site-header">
    <a class="brand" href="#home" @click="closeMenu">
      SMEY<span>.</span>
    </a>

    <button
      class="mobile-menu-button"
      type="button"
      :aria-label="menuOpen ? 'Close menu' : 'Open menu'"
      @click="menuOpen = !menuOpen"
    >
      <X v-if="menuOpen" :size="21" />
      <Menu v-else :size="21" />
    </button>

    <nav
      :class="['main-nav', { 'is-open': menuOpen }]"
      aria-label="Main navigation"
    >
      <a href="#home" @click="closeMenu">Home</a>
      <a href="#about" @click="closeMenu">About</a>
      <a href="#projects" @click="closeMenu">Projects</a>
      <a href="#contact" @click="closeMenu">Contact</a>
    </nav>

    <a
      :href="`${BASE_URL}images/CV_Theng%20Ratanakraksmey.pdf`"
      target="_blank"
      rel="noopener noreferrer"
    >
      Download CV
      <ArrowDown :size="15" />
    </a>
  </header>

  <main>
    <!-- HERO -->
    <section id="home" class="hero page-width">
      <div class="hero-copy">
        <span class="eyebrow">INTEGRATION DEVELOPER</span>

        <h1>
          Hi, I'm Theng<br />
          <span>Ratanakraksmey.</span>
        </h1>

        <p class="hero-description">
           I connect devices, APIs, and business systems into reliable,
            easy-to-use solutions.
        </p>

        <div class="hero-actions">
          <a class="button button-dark" href="#projects">
            Explore Projects
            <ArrowUpRight :size="17" />
          </a>

          <a class="button button-light" href="#contact">
            <Mail :size="17" />
            Contact Me
          </a>
        </div>

        <div class="social-links">
          <a
            href="https://github.com/Ratanakraksmey-Theng"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="GitHub"
          >
            <Github :size="19" />
          </a>

          <a
            href="https://www.instagram.com/smey_ratanak?utm_source=qr&mdxt=ZXZ0dGg4NXZxZHZz"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Instagram"
          >
            <Instagram :size="19" />
          </a>

          <a
            href="https://www.linkedin.com/in/raksmey-theng-962158429"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="LinkedIn"
          >
            <Linkedin :size="19" />
          </a>
        </div>
      </div>

      <div class="hero-photo-wrap">
  <img
    class="hero-photo"
    :src="`${BASE_URL}images/307912617.jpg`"
    alt="Portrait of Theng Ratanakraksmey"
  />

  

<svg class="santa-hat" viewBox="0 0 150 115">
  <!-- Red curved hat -->
  <path
    d="M18 83
       C35 53 51 17 88 8
       C102 5 108 13 101 26
       C91 43 111 61 126 76
       L18 83Z"
    fill="#D7192D"
  />

  <!-- White fluffy brim -->
  <path
    d="M12 80
       C38 69 93 64 132 77
       C145 82 137 99 121 99
       C83 91 43 101 17 96
       C5 94 3 85 12 80Z"
    fill="#FFFFFF"
  />

  <!-- Pom pom -->
  <circle cx="101" cy="12" r="12" fill="white"/>
  <circle cx="101" cy="12" r="8" fill="#F8F8F8"/>
</svg>



  <div class="photo-caption">
          <span class="status-dot"></span>
          IT Student · Integration Developer
        </div>
      </div>
    </section>

    <!-- TECHNOLOGY STACK -->
    <TechStackMarquee />

    <!-- FEATURED PROJECTS -->
    <section id="projects" class="projects-section page-width">
      <div class="section-topline">
        <div>
          <span class="eyebrow">SELECTED WORK</span>
          <h2 class="section-title">Featured Projects</h2>
        </div>

        <span class="section-count">
          {{ String(projects.length).padStart(2, '0') }} PROJECTS
        </span>
      </div>

      <div class="project-grid">
        <article
          v-for="(project, index) in projects"
          :key="project.name"
          class="project-card"
        >
          
<div :class="['project-image', { 'project-image-logo': project.logo }]">
  <img
    v-if="project.image"
    :src="project.image"
    :alt="`${project.name} project preview`"
    loading="lazy"
  />

  <div v-else class="project-placeholder">
    <div class="placeholder-icon">
      <Wallet :size="42" />
    </div>

    <span class="placeholder-label">PERSONAL FINANCE</span>
    <h3>Daily Finance</h3>
    <p>Manage. Track. Understand.</p>

    <span class="placeholder-status">
      <span class="status-dot"></span>
      {{ project.status }}
    </span>
  </div>
</div>


          <div class="project-content">
            <div class="project-index">
              0{{ index + 1 }} / PROJECT
            </div>

            <h3>{{ project.name }}</h3>

            <p>{{ project.description }}</p>

            <div class="tag-list">
              <span
                v-for="tag in project.tags"
                :key="tag"
              >
                {{ tag }}
              </span>
            </div>

            <!-- PROJECT ACTIONS -->
            
<!-- PROJECT ACTIONS -->
<div
  v-if="project.liveUrl || project.githubUrl || project.status"
  class="project-actions"
>
  <a
    v-if="project.liveUrl"
    :href="project.liveUrl"
    class="project-button project-button-primary"
    target="_blank"
    rel="noopener noreferrer"
  >
    Live Demo
    <ArrowUpRight :size="16" />
  </a>

  <a
    v-if="project.githubUrl"
    :href="project.githubUrl"
    class="project-button project-button-secondary"
    target="_blank"
    rel="noopener noreferrer"
  >
    GitHub
    <Github :size="16" />
  </a>

  <span
    v-if="project.status"
    class="project-button project-button-disabled"
  >
    <span class="status-dot"></span>
    {{ project.status }}
  </span>
</div>

          </div>
        </article>
      </div>
    </section>

    <!-- ABOUT -->
    <section id="about" class="about-section">
      <div class="page-width about-inner">
        <div>
          <span class="eyebrow">A LITTLE ABOUT ME</span>

          <h2 class="section-title">
            Connecting devices<br />
            and systems.
          </h2>
        </div>

        <div class="about-copy">
          <p>
             I'm a Computer Technology student at Cambodian Mekong University
            (CMU) with a focus on system integration, web development, and
            backend design. I enjoy connecting devices, APIs, and software into
            one reliable workflow that solves real-world problems.
          </p>

          <div class="about-facts">
            <div>
              <span>EDUCATION</span>
              <strong>Cambodian Mekong University</strong>
            </div>

            <div>
              <span>FIELD</span>
              <strong>B.Sc. in Computer Technology</strong>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="contact-section page-width">
      <span class="eyebrow">HAVE A PROJECT IN MIND?</span>

      <h2 class="section-title">Let's work together.</h2>

      <p>
        I'm always interested in learning, building, and collaborating
        on useful projects.
      </p>

      <a
        class="button button-dark"
        href="https://t.me/Raksmey_thengratanak"
        target="_blank"
        rel="noopener noreferrer"
      >
        <Mail :size="17" />
        Get in touch
      </a>
    </section>
  </main>

  
<!-- FOOTER -->
<footer class="site-footer page-width">
  <a class="brand" href="#home">
    SMEY<span>.</span>
  </a>

  <div class="footer-message">
    <p>
      "Great things are built one line of code at a time.
      Keep learning, keep creating, and never stop improving."
    </p>
    <span>— Theng Ratanakraksmey</span>
  </div>

  <span>
    © {{ new Date().getFullYear() }} Theng Ratanakraksmey
  </span>

  <a href="#home">Back to top ↑</a>
</footer>
<RouterView />

</template>
