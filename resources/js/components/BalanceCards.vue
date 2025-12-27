<template>
  <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
    <div class="rounded-lg border bg-white shadow-sm p-6">
      <div class="text-center">
        <div class="text-3xl font-bold text-gray-900">
          ${{ user.balance?.split(".")[0] || "0" }}
          <span class="text-lg">.{{ user.balance?.split(".")[1] || "00" }}</span>
        </div>
        <div class="text-sm text-gray-500 mt-1">USD Balance</div>
      </div>
    </div>

    <div class="rounded-lg border bg-white shadow-sm p-6">
      <div class="text-center">
        <div class="text-3xl font-bold text-gray-900">
          {{ assets[0]?.amount || "0" }}
          <span class="text-lg text-red-500">-{{ assets[0]?.locked_amount || "0" }}</span>
        </div>
        <div class="text-sm text-gray-500 mt-1">{{ assets[0]?.symbol || "BTC" }}</div>
      </div>
    </div>

    <div class="rounded-lg border bg-white shadow-sm p-6">
      <div class="text-center">
        <div class="text-3xl font-bold text-gray-900">
          {{ assets[1]?.amount || "0" }}
          <span class="text-lg text-red-500">-{{ assets[1]?.locked_amount || "0" }}</span>
        </div>
        <div class="text-sm text-gray-500 mt-1">{{ assets[1]?.symbol || "ETH" }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  user: {
    type: Object,
    default: () => ({})
  },
  assets: {
    type: Array,
    default: () => []
  }
})
</script>