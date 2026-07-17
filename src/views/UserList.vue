<template>
  <Layout>
    <div class="max-w-4xl mx-auto">
      <!-- Header List -->
      <div class="flex justify-between items-center mb-6">
        <div>
          <h2 class="text-2xl font-bold text-gray-900">Daftar Pengguna</h2>
          <p class="text-gray-500 text-sm">Kelola seluruh data pengguna yang terdaftar.</p>
        </div>
        <router-link to="/add" class="px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white font-medium rounded shadow transition">
          + Tambah User
        </router-link>
      </div>

      <!-- Loading Indicator -->
      <div v-if="loading" class="text-center text-gray-500 py-10 font-medium">
        Memuat data pengguna...
      </div>
      
      <!-- Tabel List -->
      <div v-else class="overflow-x-auto bg-white rounded-lg border border-gray-200">
        <table class="table-auto w-full border border-collapse text-sm text-left">
          <thead class="bg-gray-200">
            <tr>
              <th class="px-4 py-2 border text-center">Avatar</th>
              <th class="px-4 py-2 border">Nama</th>
              <th class="px-4 py-2 border">Email</th>
              <th class="px-4 py-2 border text-center">Aksi</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="user in users" :key="user.id" class="hover:bg-gray-50 transition">
              <td class="px-4 py-2 border text-center">
                <img :src="user.avatar" alt="avatar" class="w-10 h-10 rounded-full mx-auto object-cover border border-gray-100" />
              </td>
              <td class="px-4 py-2 border font-medium text-gray-800">{{ user.name }}</td>
              <td class="px-4 py-2 border text-gray-600">{{ user.email }}</td>
              <td class="px-4 py-2 border text-center space-x-2">
                <button @click="editUser(user.id)" class="text-blue-600 hover:underline">Edit</button>
                <button @click="deleteUser(user.id)" class="text-red-600 hover:underline">Hapus</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'

const users = ref([])
const loading = ref(true)
const router = useRouter()
const API_URL = 'https://6a51e66f78ecba6073e246c6.mockapi.io/users'

// Ambil data dari API saat komponen dimuat
onMounted(async () => {
  try {
    const res = await fetch(API_URL)
    users.value = await res.json()
  } catch (error) {
    console.error("Gagal memuat data:", error)
  } finally {
    loading.value = false
  }
})

// Fungsi Navigasi ke halaman edit
const editUser = (id) => {
  router.push(`/edit/${id}`)
}

// Fungsi Hapus User dari MockAPI dan state lokal
const deleteUser = async (id) => {
  if (confirm('Yakin ingin menghapus user ini?')) {
    try {
      await fetch(`${API_URL}/${id}`, {
        method: 'DELETE'
      })
      // Update state lokal tanpa reload page
      users.value = users.value.filter(u => u.id !== id)
    } catch (error) {
      console.error("Gagal menghapus user:", error)
    }
  }
}
</script>