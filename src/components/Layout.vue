<template>
  <div class="min-h-screen bg-gray-100">
    <!-- Header -->
    <header class="bg-blue-600 text-white px-6 py-4 flex justify-between items-center shadow-md">
      <router-link to="/" class="text-xl font-bold hover:opacity-90">
        UserManager
      </router-link>
      
      <nav class="space-x-4">
        <router-link to="/" class="hover:underline">Home</router-link>
        <router-link to="/add" class="hover:underline">Tambah User</router-link>
      </nav>
    </header>

    <!-- Main Content -->
    <main class="p-6">
      <div class="max-w-4xl mx-auto bg-white p-6 rounded-lg shadow">
        <slot />
      </div>
    </main>
  </div>
</template>