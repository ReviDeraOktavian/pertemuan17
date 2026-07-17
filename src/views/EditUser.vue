<template>
  <Layout>
    <div class="max-w-md mx-auto">
      <h2 class="text-2xl font-bold mb-4 text-center">Edit User</h2>

      <form @submit.prevent="updateUser" class="space-y-4">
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
          <button type="submit" class="w-1/2 bg-green-600 hover:bg-green-700 text-white py-2 rounded transition font-medium shadow-md">
            Update
          </button>
        </div>
      </form>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'

const route = useRoute()
const router = useRouter()
const form = ref({ name: '', email: '', avatar: '' })
const API_URL = 'https://6a51e66f78ecba6073e246c6.mockapi.io/users'

// Mengambil data user berdasarkan ID saat halaman diakses
onMounted(async () => {
  try {
    const res = await fetch(`${API_URL}/${route.params.id}`)
    if (res.ok) {
      const data = await res.json()
      form.value = { ...data }
    } else {
      console.error("User tidak ditemukan")
      router.push('/')
    }
  } catch (error) {
    console.error("Gagal memuat data user:", error)
  }
})

// Fungsi Update User menggunakan metode PUT
const updateUser = async () => {
  try {
    await fetch(`${API_URL}/${route.params.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value)
    })
    router.push('/')
  } catch (error) {
    console.error("Gagal mengubah data user:", error)
  }
}
</script>