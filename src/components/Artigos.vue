<template>
  <div class="secao">
    <h2>Artigos Recentes - Fotos de Marte</h2>

    <div v-if="loading" class="text-center py-8">
      <p class="text-gray-600 dark:text-gray-400">⏳ Carregando fotos de Marte...</p>
    </div>

    <div v-if="error" class="bg-yellow-100 border border-yellow-400 text-yellow-800 px-4 py-3 rounded mb-4">
      <p><strong>Aviso:</strong> {{ error }}</p>
    </div>

    <div v-if="photos && photos.length" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      <div v-for="photo in photos.slice(0, 6)" :key="photo.id" class="bg-white dark:bg-gray-800 rounded-lg shadow-md overflow-hidden">
        <img :src="photo.img_src" :alt="photo.camera.full_name" class="w-full h-48 object-cover" />
        <div class="p-4">
          <h3 class="text-lg font-semibold mb-2">{{ photo.camera.full_name }}</h3>
          <p class="text-sm text-gray-600 dark:text-gray-400">Rover: {{ photo.rover.name }}</p>
          <p class="text-sm text-gray-600 dark:text-gray-400">Data: {{ photo.earth_date }}</p>
        </div>
      </div>
    </div>

    <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      <div v-for="(img, idx) in fallbackImages.slice(0,6)" :key="idx" class="bg-white dark:bg-gray-800 rounded-lg shadow-md overflow-hidden">
        <img :src="img" alt="Exemplo Marte" class="w-full h-48 object-cover" />
        <div class="p-4">
          <h3 class="text-lg font-semibold mb-2">Imagem de Exemplo</h3>
          <p class="text-sm text-gray-600 dark:text-gray-400">Fonte: Exemplo público</p>
        </div>
      </div>
    </div>

    <div class="mt-4 flex gap-3">
      <button @click="fetchPhotos" class="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">🔄 Atualizar</button>
      <button @click="clearCache" class="px-4 py-2 bg-gray-600 text-white rounded hover:bg-gray-700">🗑 Limpar Cache</button>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

const FALLBACK_IMAGES = [
  'https://mars.nasa.gov/system/downloadable_items/50837_PIA23764-16.jpg',
  'https://mars.nasa.gov/system/downloadable_items/48661_PIA23364-16.jpg',
  'https://mars.nasa.gov/system/downloadable_items/48658_2-PIA23361.jpg',
  'https://mars.nasa.gov/system/downloadable_items/48664_PIA23366-16.jpg',
  'https://mars.nasa.gov/system/downloadable_items/48666_PIA23368-16.jpg',
  'https://mars.nasa.gov/system/downloadable_items/48672_PIA23374-16.jpg'
]

export default {
  name: "ArtigosPage",
  data() {
    return {
      photos: [],
      loading: true,
      error: null,
      fallbackImages: FALLBACK_IMAGES,
    }
  },
  methods: {
    async fetchPhotos() {
      this.loading = true
      this.error = null

      try {
        // cache por dia para evitar atingir limite
        const cached = localStorage.getItem('marsPhotosCache')
        const cachedDate = localStorage.getItem('marsPhotosCacheDate')
        const today = new Date().toISOString().split('T')[0]
        if (cached && cachedDate === today) {
          this.photos = JSON.parse(cached)
          this.loading = false
          console.log('Usando fotos de Marte do cache local')
          return
        }

        const key = process.env.VUE_APP_NASA_API_KEY || 'DEMO_KEY'
        console.log('Buscando fotos de Marte com chave:', key === 'DEMO_KEY' ? 'DEMO_KEY' : 'Chave customizada')
        const resp = await axios.get('https://api.nasa.gov/mars-photos/api/v1/rovers/curiosity/photos', {
          params: {
            sol: 1000,
            api_key: key,
            page: 1
          },
          timeout: 10000
        })

        this.photos = resp.data.photos || []

        if (!this.photos.length) {
          this.error = 'Nenhuma foto retornada pela API para o sol especificado. Mostrando imagens de exemplo.'
        }

        // salvar cache
        localStorage.setItem('marsPhotosCache', JSON.stringify(this.photos))
        localStorage.setItem('marsPhotosCacheDate', today)
      } catch (e) {
        console.error('Erro ao carregar fotos de Marte:', e.message)
        if (e.response?.status === 429) {
          this.error = 'Limite de requisições atingido. Aguarde ou registre sua chave em .env (VUE_APP_NASA_API_KEY)'
        } else if (e.response?.status === 403) {
          this.error = 'Chave de API inválida. Verifique .env'
        } else if (e.message === 'Network Error') {
          this.error = 'Erro de rede. Verifique sua conexão.'
        } else {
          this.error = 'Erro ao carregar fotos de Marte. Mostrando imagens de exemplo.'
        }

        // tentar usar cache anterior
        const cachedFallback = localStorage.getItem('marsPhotosCache')
        if (cachedFallback) {
          this.photos = JSON.parse(cachedFallback)
        } else {
          // quando não há cache, deixar photos vazio para mostrar fallbackImages
          this.photos = []
        }
      } finally {
        this.loading = false
      }
    },
    clearCache() {
      localStorage.removeItem('marsPhotosCache')
      localStorage.removeItem('marsPhotosCacheDate')
      this.error = null
      this.fetchPhotos()
    }
  },
  mounted() {
    this.fetchPhotos()
  },
}
</script>
