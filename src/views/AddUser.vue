<template>
  <Layout>
    <div class="max-w-md mx-auto">
      <h2 class="text-2xl font-bold mb-4 text-center">Tambah Pengguna Baru</h2>
      
      <form @submit.prevent="submitUser" class="space-y-4">
        <div>
          <label class="block mb-1 font-medium text-gray-700">Nama:</label>
          <input v-model="form.name" class="w-full border p-2 rounded focus:ring focus:ring-blue-200 outline-none" required />
        </div>

        <div>
          <label class="block mb-1 font-medium text-gray-700">Email:</label>
          <input v-model="form.email" type="email" class="w-full border p-2 rounded focus:ring focus:ring-blue-200 outline-none" required />
        </div>

        <div>
          <label class="block mb-1 font-medium text-gray-700">Avatar (URL):</label>
          <input v-model="form.avatar" type="url" class="w-full border p-2 rounded focus:ring focus:ring-blue-200 outline-none" />
        </div>

        <div class="flex gap-2">
          <button type="button" @click="router.push('/')" class="w-1/2 bg-gray-200 hover:bg-gray-300 text-gray-700 py-2 rounded transition font-medium">
            Batal
          </button>
          <button type="submit" :disabled="isSubmitting" class="w-1/2 bg-green-600 hover:bg-green-700 text-white py-2 rounded transition font-medium shadow-md disabled:opacity-50">
            {{ isSubmitting ? 'Memproses...' : 'Simpan' }}
          </button>
        </div>
      </form>
    </div>
  </Layout>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'

const form = ref({ name: '', email: '', avatar: '' })
const isSubmitting = ref(false)
const router = useRouter()
const API_URL = 'https://6a51e66f78ecba6073e246c6.mockapi.io/users'

const submitUser = async () => {
  isSubmitting.value = true
  try {
    await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value)
    })
    router.push('/')
  } catch (error) {
    console.error("Gagal menambahkan user:", error)
  } finally {
    isSubmitting.value = false
  }
}
</script>