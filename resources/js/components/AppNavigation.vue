<template>
  <nav class="bg-white border-b">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex space-x-8">
        <a
          href="#"
          class="border-b-2 border-blue-500 py-4 px-1 text-sm font-medium text-blue-600"
        >
          Dashboard
        </a>
        <button
          @click="$emit('openOrderForm')"
          class="border-b-2 border-transparent py-4 px-1 text-sm font-medium text-gray-500 hover:text-gray-700 hover:border-gray-300"
        >
          Buy/Sell
        </button>
      </div>
    </div>
  </nav>
</template>

<script setup>
defineEmits(['openOrderForm'])
</script>