<template>
  <div class="secao">
    <h2>Imagem Astronômica do Dia (APOD)</h2>

    <div v-if="loading" class="text-center py-8">
      <p class="text-gray-600 dark:text-gray-400">⏳ Carregando imagem da NASA...</p>
    </div>

    <div v-if="error" class="bg-yellow-100 border border-yellow-400 text-yellow-800 px-4 py-3 rounded mb-4">
      <p><strong>ℹ️ Aviso:</strong> {{ error }}</p>
      <p class="text-sm mt-2">💡 <strong>Solução:</strong> Para obter sua chave API da NASA, visite <a href="https://api.nasa.gov/" target="_blank" class="underline">https://api.nasa.gov/</a> e atualize o arquivo <code>.env</code></p>
    </div>

    <div v-if="apod">
      <div class="mt-4 mb-6">
        <img v-if="isImage" :src="apod.url" :alt="apod.title" class="w-full rounded-lg shadow-md max-h-96 object-cover" />
        <iframe v-else :src="apod.url" class="w-full h-96 rounded-lg border" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
      </div>

      <div class="bg-gray-50 dark:bg-gray-900 p-4 rounded-lg">
        <h3 class="text-2xl font-semibold text-gray-900 dark:text-white">{{ apod.title }}</h3>
        <p class="text-sm text-gray-500 dark:text-gray-400 mt-1">📅 {{ apod.date }}</p>
        <p v-if="usesFallback" class="text-xs bg-blue-100 dark:bg-blue-900 text-blue-800 dark:text-blue-200 p-2 rounded mt-2">ℹ️ Imagem de exemplo (dados em cache ou fallback)</p>
        
        <p class="mt-4 text-gray-700 dark:text-gray-300 leading-relaxed">{{ apod.explanation }}</p>
        
        <p class="mt-4 text-xs text-gray-500 dark:text-gray-400">
          <strong>📸 Crédito:</strong> {{ apod.copyright || 'NASA' }}
        </p>
      </div>

      <div class="mt-6 flex gap-4">
        <button @click="fetchApod" class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition font-medium">
          🔄 Atualizar
        </button>
        <a href="https://api.nasa.gov/" target="_blank" class="px-6 py-2 bg-gray-600 text-white rounded-lg hover:bg-gray-700 transition font-medium">
          🔑 Obter Chave API
        </a>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

const FALLBACK_DATA = {
  title: "Nebulosa de Órion - Imagem de Exemplo",
  date: new Date().toISOString().split('T')[0],
  url: "https://upload.wikimedia.org/wikipedia/commons/thumb/6/68/Orion_Nebula_-_Hubble_2006_full_res_corrected.jpg/1280px-Orion_Nebula_-_Hubble_2006_full_res_corrected.jpg",
  explanation: "Esta é uma imagem de exemplo da Nebulosa de Órion capturada pelo Telescópio Espacial Hubble. Configure sua chave da API NASA em .env para ver a imagem real do dia. Acesse https://api.nasa.gov/ para obter sua chave gratuita.",
  copyright: "NASA/ESA/Hubble",
  media_type: "image"
}

export default {
  name: 'NasaApod',
  data() {
    return {
      apod: null,
      loading: true,
      error: null,
      usesFallback: false,
    }
  },
  computed: {
    isImage() {
      return this.apod && this.apod.media_type === 'image'
    },
  },
  methods: {
    async fetchApod() {
      this.loading = true
      this.error = null
      this.usesFallback = false
      
      try {
        // Verificar cache local primeiro
        const cached = localStorage.getItem('nasaApodCache')
        const cachedDate = localStorage.getItem('nasaApodCacheDate')
        const today = new Date().toISOString().split('T')[0]
        
        if (cached && cachedDate === today) {
          console.log('✅ Usando APOD do cache local')
          this.apod = JSON.parse(cached)
          this.loading = false
          return
        }

        const key = process.env.VUE_APP_NASA_API_KEY || 'DEMO_KEY'
        console.log('🔄 Buscando APOD com:', key === 'DEMO_KEY' ? 'DEMO_KEY' : 'Chave customizada')
        
        const response = await axios.get('https://api.nasa.gov/planetary/apod', {
          params: {
            api_key: key,
            thumbs: true
          },
          timeout: 8000
        })
        
        this.apod = response.data
        
        // Salvar em cache local
        localStorage.setItem('nasaApodCache', JSON.stringify(this.apod))
        localStorage.setItem('nasaApodCacheDate', today)
        
        console.log('✅ APOD carregado com sucesso:', this.apod.title)
      } catch (error) {
        console.error('❌ Erro ao carregar APOD:', error.message)
        
        // Tentar usar cache de dia anterior
        const cachedFallback = localStorage.getItem('nasaApodCache')
        if (cachedFallback) {
          console.log('📦 Usando APOD do cache anterior')
          this.apod = JSON.parse(cachedFallback)
          this.error = 'Usando dados em cache de dia anterior (API indisponível agora)'
          this.usesFallback = true
        } else {
          // Usar imagem de exemplo
          console.log('🎨 Usando imagem de exemplo')
          this.apod = FALLBACK_DATA
          this.usesFallback = true
          
          if (error.response?.status === 429) {
            this.error = 'Limite de requisições atingido. DEMO_KEY tem 50 req/hora. Aguarde ou configure uma chave própria em .env'
          } else if (error.response?.status === 403) {
            this.error = 'Chave de API inválida ou expirada no arquivo .env'
          } else if (error.message === 'Network Error' || error.code === 'ECONNABORTED') {
            this.error = 'Erro de conexão ou timeout. Verifique sua internet.'
          } else {
            this.error = 'Não foi possível carregar a API. Mostrando imagem de exemplo.'
          }
        }
      } finally {
        this.loading = false
      }
    },
  },
  mounted() {
    this.fetchApod()
    
    // Tentar atualizar a cada 30 minutos
    this.refreshInterval = setInterval(() => {
      console.log('🔄 Tentando atualizar APOD...')
      this.fetchApod()
    }, 30 * 60 * 1000)
  },
  beforeUnmount() {
    if (this.refreshInterval) {
      clearInterval(this.refreshInterval)
    }
  },
}
</script>

<style scoped>
img {
  max-height: 500px;
  object-fit: cover;
  display: block;
  margin: 0 auto;
}
</style>
