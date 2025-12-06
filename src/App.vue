<template>
  <div id="app">
    <header>
      <h1>Blog Científico</h1>
      <nav>
        <a href="#home">Home</a>
        <a href="#sobre">Sobre</a>
        <a href="#artigos">Artigos</a>
        <a href="#contato">Contato</a>
      </nav>
      <button @click="toggleDarkMode" class="dark-mode-toggle">
        {{ isDarkMode ? '🌞 Light Mode' : '🌙 Dark Mode' }}
      </button>
    </header>

    <main>
      <section id="home"><NasaApod /></section>
      <section id="sobre"><Sobre /></section>
      <section id="artigos"><Artigos /></section>
      <section id="contato"><Contato /></section>
    </main>
  </div>
</template>

<script>
import Sobre from "./components/Sobre.vue";
import Artigos from "./components/Artigos.vue";
import Contato from "./components/Contato.vue";
import NasaApod from "./components/NasaApod.vue";

export default {
  name: "App",
  components: { NasaApod, Sobre, Artigos, Contato },
  data() {
    return {
      isDarkMode: false,
    };
  },
  mounted() {
    // Check for saved dark mode preference
    if (localStorage.getItem('darkMode') === 'true') {
      this.isDarkMode = true;
      document.body.classList.add('dark-mode');
    }
  },
  methods: {
    toggleDarkMode() {
      this.isDarkMode = !this.isDarkMode;
      if (this.isDarkMode) {
        document.documentElement.classList.add('dark');
        document.body.classList.add('dark-mode');
        localStorage.setItem('darkMode', 'true');
      } else {
        document.documentElement.classList.remove('dark');
        document.body.classList.remove('dark-mode');
        localStorage.setItem('darkMode', 'false');
      }
    },
  },
};
</script>

<style>
/* CSS Variables */
:root {
  --primary-color: #42b983; /* Vue green */
  --secondary-color: #34495e; /* Dark blue/gray from header */
  --accent-color: #3498db; /* A blue accent */
  --background-gradient-start: #3c3d46; /* Light mode start */
  --background-gradient-end: #373738; /* Light mode end */
  --text-color-dark: #333; /* Light mode dark text */
  --text-color-light: #fff; /* Light mode light text */
  --header-bg-start: #2c3e50; /* Light mode header start */
  --header-bg-end: #34495e; /* Light mode header end */
  --section-bg-start: #ffffff; /* Light mode section start */
  --section-bg-end: #f8f9fa; /* Light mode section end */
  --artigos-section-bg-start: #f8f9ff; /* Specific background for Artigos */
  --artigos-section-bg-end: #e8f4f8; /* Specific background for Artigos */
  --contato-section-bg-start: #fff8f8; /* Specific background for Contato */
  --contato-section-bg-end: #f8f4ff; /* Specific background for Contato */
  --font-family-base: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  --font-size-base: 1rem;
  --spacing-small: 10px;
  --spacing-medium: 20px;
  --spacing-large: 40px;
  --gap-base: 30px; /* Base gap for main content */
  --border-radius-base: 15px;
  --box-shadow-base: 0 10px 30px rgba(0,0,0,0.1);
  --transition-speed: 0.3s;
}

/* Dark Mode Variables */
body.dark-mode {
  --background-gradient-start: #1a1a2e; /* Dark mode start */
  --background-gradient-end: #16213e; /* Dark mode end */
  --text-color-dark: #f0f0f0; /* Dark mode dark text (light color) */
  --text-color-light: #333; /* Dark mode light text (darker color) */
  --header-bg-start: #0f0f1a; /* Dark mode header start */
  --header-bg-end: #1a1a2e; /* Dark mode header end */
  --section-bg-start: #22223b; /* Dark mode section start */
  --section-bg-end: #1b1b2f; /* Dark mode section end */
  --artigos-section-bg-start: #252540; /* Dark mode specific background for Artigos */
  --artigos-section-bg-end: #1f1f3a; /* Dark mode specific background for Artigos */
  --contato-section-bg-start: #2a2a45; /* Dark mode specific background for Contato */
  --contato-section-bg-end: #20203a; /* Dark mode specific background for Contato */
  --box-shadow-base: 0 10px 30px rgba(0,0,0,0.5); /* Darker shadow for dark mode */
}

/* Reset básico */
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--font-family-base);
  background: linear-gradient(135deg, var(--background-gradient-start) 0%, var(--background-gradient-end) 100%);
  color: var(--text-color-dark);
  line-height: 1.6;
  min-height: 100vh;
  transition: background-color var(--transition-speed) ease, color var(--transition-speed) ease;
}

#app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* Header */
header {
  background: linear-gradient(135deg, var(--header-bg-start) 0%, var(--header-bg-end) 100%);
  color: var(--text-color-light);
  padding: 2rem 0;
  text-align: center;
  box-shadow: 0 4px 15px rgba(0,0,0,0.3);
  position: relative;
  overflow: hidden;
}

header::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="50" cy="50" r="2" fill="rgba(255,255,255,0.1)"/></svg>');
  opacity: 0.1;
}

header h1 {
  margin: 0;
  font-size: 3rem;
  font-weight: 700;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
  position: relative;
  z-index: 1;
}

header nav {
  margin-top: 1rem;
  position: relative;
  z-index: 1;
}

header nav a {
  color: var(--text-color-light);
  text-decoration: none;
  margin: 0 var(--spacing-medium);
  font-weight: 600;
  font-size: 1.1rem;
  transition: all var(--transition-speed) ease;
  position: relative;
  padding: var(--spacing-small) 15px;
  border-radius: 25px;
}

header nav a:hover {
  color: var(--primary-color);
  background-color: rgba(255,255,255,0.1);
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

header nav a::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  width: 0;
  height: 2px;
  background-color: var(--primary-color);
  transition: all var(--transition-speed) ease;
  transform: translateX(-50%);
}

header nav a:hover::after {
  width: 100%;
}

/* Main Content */
main {
  flex-grow: 1;
  max-width: 1200px;
  margin: var(--spacing-large) auto;
  padding: 0 var(--spacing-medium);
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--gap-base);
}

.secao {
  background: linear-gradient(135deg, var(--section-bg-start) 0%, var(--section-bg-end) 100%);
  padding: var(--spacing-large);
  margin-bottom: 0;
  border-radius: var(--border-radius-base);
  box-shadow: var(--box-shadow-base);
  transition: all var(--transition-speed) ease;
  border: 1px solid rgba(255,255,255,0.2);
}

.secao:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 40px rgba(0,0,0,0.15);
}

.secao h2 {
  color: var(--secondary-color);
  border-bottom: 3px solid var(--primary-color);
  padding-bottom: 15px;
  margin-bottom: 30px;
  font-size: 2.5rem;
  font-weight: 600;
  position: relative;
}

body.dark-mode .secao h2 {
  color: var(--text-color-dark); /* Use the general dark text color for headers in dark mode */
}

.secao h2::after {
  content: '';
  position: absolute;
  bottom: -3px;
  left: 0;
  width: 50px;
  height: 3px;
  background: linear-gradient(90deg, var(--primary-color), var(--accent-color));
}

/* Artigos específicos */
#artigos .secao {
  background: linear-gradient(135deg, var(--artigos-section-bg-start) 0%, var(--artigos-section-bg-end) 100%);
}

#contato .secao {
  background: linear-gradient(135deg, var(--contato-section-bg-start) 0%, var(--contato-section-bg-end) 100%);
}

/* Dark mode toggle button styles */
.dark-mode-toggle {
  background-color: var(--primary-color);
  color: var(--text-color-light);
  border: none;
  padding: 10px 15px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  position: absolute;
  top: 20px;
  right: 20px;
  transition: all var(--transition-speed) ease;
  box-shadow: var(--box-shadow-base);
}

.dark-mode-toggle:hover {
  background-color: var(--accent-color);
  transform: translateY(-2px);
}

body.dark-mode .dark-mode-toggle {
  background-color: var(--secondary-color);
  color: var(--primary-color);
}

/* Responsividade */
@media (max-width: 1024px) {
  main {
    max-width: 900px;
    margin: 30px auto;
    gap: calc(var(--gap-base) - 5px);
  }

  .secao {
    padding: 30px;
  }

  .secao h2 {
    font-size: 2.2rem;
  }
}

@media (max-width: 768px) {
  header {
    padding: 1.5rem 0;
  }

  header h1 {
    font-size: 2.5rem;
  }

  header nav a {
    display: block;
    margin: var(--spacing-small) 0;
    padding: 12px 20px;
  }

  main {
    margin: var(--spacing-medium) auto;
    padding: 0 15px;
    gap: var(--spacing-medium);
  }

  .secao {
    padding: 25px;
    border-radius: 12px;
  }

  .secao h2 {
    font-size: 2rem;
  }
}

@media (max-width: 480px) {
  header h1 {
    font-size: 2rem;
  }

  header nav {
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  header nav a {
    margin: 8px 0;
    padding: var(--spacing-small) 15px;
    font-size: var(--font-size-base);
  }

  main {
    margin: 15px auto;
    padding: 0 var(--spacing-small);
    gap: var(--spacing-small);
  }

  .secao {
    padding: var(--spacing-medium);
    border-radius: 10px;
  }

  .secao h2 {
    font-size: 1.8rem;
    margin-bottom: var(--spacing-medium);
  }
}

/* Animações */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.secao {
  animation: fadeInUp 0.6s ease-out;
}

.secao:nth-child(1) { animation-delay: 0.1s; }
.secao:nth-child(2) { animation-delay: 0.2s; }
.secao:nth-child(3) { animation-delay: 0.3s; }

/* Scroll suave */
html {
  scroll-behavior: smooth;
}

/* Botões e links */
a {
  transition: all var(--transition-speed) ease;
}

button {
  transition: all var(--transition-speed) ease;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}</style>
