<template>
  <div class="secao">
    <h2>Contato</h2>
    <p class="text-gray-700 dark:text-gray-300 mb-4">
      Entre em contato conosco para dúvidas, sugestões ou colaborações.<br />
      Estamos sempre abertos a novas ideias e parcerias.
    </p>
    
    <h3 class="text-2xl font-semibold mb-4 mt-6">Informações de Contato</h3>
    <ul class="list-none p-0 text-gray-700 dark:text-gray-300">
      <li class="mb-2">📧 Email: contato@blogcientifico.com</li>
      <li class="mb-2">📞 Telefone: (11) 1234-5678</li>
      <li class="mb-2">📍 Endereço: Rua da Ciência, 123 - São Paulo, SP</li>
    </ul>
    
    <h3 class="text-2xl font-semibold mb-4 mt-6">Envie uma Mensagem</h3>
    <form @submit.prevent="submitForm" class="max-w-md mx-auto text-left">
      <div class="mb-4">
        <label for="nome" class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Nome:</label>
        <input type="text" id="nome" v-model="form.nome" class="w-full px-3 py-2 border border-gray-300 rounded-md bg-white dark:bg-gray-700 dark:text-white" />
      </div>
      
      <div class="mb-4">
        <label for="email" class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Email:</label>
        <input type="email" id="email" v-model="form.email" class="w-full px-3 py-2 border border-gray-300 rounded-md bg-white dark:bg-gray-700 dark:text-white" />
      </div>
      
      <div class="mb-4">
        <label for="mensagem" class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Mensagem:</label>
        <textarea id="mensagem" v-model="form.mensagem" rows="5" class="w-full px-3 py-2 border border-gray-300 rounded-md bg-white dark:bg-gray-700 dark:text-white"></textarea>
      </div>
      
      <button type="submit" class="px-6 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 transition">Enviar</button>
      <p v-if="submitMessage" class="mt-2 text-green-600">{{ submitMessage }}</p>
    </form>
  </div>
</template>

<script>
export default {
  name: 'ContatoPage',
  data() {
    return {
      form: {
        nome: '',
        email: '',
        mensagem: ''
      },
      submitMessage: ''
    }
  },
  methods: {
    submitForm() {
      // Simple validation
      if (this.form.nome && this.form.email && this.form.mensagem) {
        this.submitMessage = 'Mensagem enviada com sucesso! Obrigado pelo contato.'
        this.form = { nome: '', email: '', mensagem: '' }
        setTimeout(() => { this.submitMessage = '' }, 3000)
      } else {
        alert('Por favor, preencha todos os campos.')
      }
    }
  }
}
</script>