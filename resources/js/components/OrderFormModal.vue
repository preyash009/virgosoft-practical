<template>
  <div
    v-if="isOpen"
    class="fixed inset-0 z-50 flex items-center justify-center bg-black/50 p-4"
  >
    <div class="w-full max-w-md bg-white rounded-lg border shadow-sm">
      <div class="p-6">
        <div class="flex items-center justify-between mb-6">
          <h3 class="text-lg font-semibold">Buy/Sell Cryptocurrency</h3>
          <button 
            @click="$emit('close')"
            class="inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium transition-colors focus-visible:outline-none hover:bg-gray-100 h-9 w-9"
          >
            <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

        <form @submit.prevent="$emit('submit')" class="space-y-4">
          <div>
            <Label>Transaction Type</Label>
            <div class="flex mt-2">
              <Button
                type="button"
                :class="formData.side === 'buy' ? 'bg-blue-600 text-white hover:bg-blue-700' : 'border border-gray-300 bg-white hover:bg-gray-50'"
                class="flex-1 rounded-r-none"
                @click="$emit('update:formData', { ...formData, side: 'buy' })"
              >
                BUY
              </Button>
              <Button
                type="button"
                :class="formData.side === 'sell' ? 'bg-blue-600 text-white hover:bg-blue-700' : 'border border-gray-300 bg-white hover:bg-gray-50'"
                class="flex-1 rounded-l-none"
                @click="$emit('update:formData', { ...formData, side: 'sell' })"
              >
                SELL
              </Button>
            </div>
          </div>

          <div>
            <Label for="symbol">Cryptocurrency</Label>
            <select
              id="symbol"
              :value="formData.symbol"
              @change="$emit('update:formData', { ...formData, symbol: $event.target.value })"
              class="flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500 mt-2"
            >
              <option value="BTC">Bitcoin (BTC)</option>
              <option value="ETH">Ethereum (ETH)</option>
            </select>
          </div>

          <div>
            <Label for="amount">Amount</Label>
            <Input
              id="amount"
              :model-value="formData.amount"
              @update:model-value="$emit('update:formData', { ...formData, amount: $event })"
              type="number"
              step="0.0001"
              placeholder="0.0000"
            />
          </div>

          <div>
            <Label for="price">Price (USD)</Label>
            <Input
              id="price"
              :model-value="formData.price"
              @update:model-value="$emit('update:formData', { ...formData, price: $event })"
              type="number"
              step="0.01"
              placeholder="0.00"
            />
          </div>

          <div class="flex gap-3 pt-4">
            <Button
              type="button"
              variant="destructive"
              class="flex-1"
              @click="$emit('close')"
            >
              Cancel
            </Button>
            <Button 
              type="submit" 
              class="flex-1 bg-blue-600 text-white hover:bg-blue-700"
            >
              Confirm Order
            </Button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { Button } from '@/components/ui/button'
import { Label } from '@/components/ui/label'
import { Input } from '@/components/ui/input'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'

defineProps({
  isOpen: {
    type: Boolean,
    default: false
  },
  formData: {
    type: Object,
    required: true
  }
})

defineEmits(['close', 'submit', 'update:formData'])
</script>