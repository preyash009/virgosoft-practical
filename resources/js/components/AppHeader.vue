<template>
    <header class="bg-white shadow-sm border-b">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex items-center">
                    <h1 class="text-2xl font-bold text-gray-900">Virgosoft</h1>
                </div>

                <div class="flex items-center space-x-4">
                    <button
                        @click="$emit('openOrderForm')"
                        class="inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50 bg-blue-600 text-white hover:bg-blue-700 h-10 px-4 py-2"
                    >
                        Buy/Sell
                    </button>
                    <div class="relative" ref="dropdownRef">
                        <span
                            @click="toggleDropdown"
                            class="text-sm font-medium text-gray-700 cursor-pointer hover:text-gray-900"
                            >{{ user.email }}</span
                        >
                        <div
                            v-show="showDropdown"
                            class="absolute right-0 mt-2 w-48 bg-white rounded-md shadow-lg py-1 z-10"
                        >
                            <button
                                @click="$emit('logout')"
                                class="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100"
                            >
                                Logout
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

defineProps({
    user: {
        type: Object,
        default: () => ({}),
    },
});

defineEmits(["logout", "openOrderForm"]);

const showDropdown = ref(false);
const dropdownRef = ref(null);

function toggleDropdown() {
    showDropdown.value = !showDropdown.value;
}

function handleClickOutside(event) {
    if (dropdownRef.value && !dropdownRef.value.contains(event.target)) {
        showDropdown.value = false;
    }
}

onMounted(() => {
    document.addEventListener('click', handleClickOutside);
});

onUnmounted(() => {
    document.removeEventListener('click', handleClickOutside);
});
</script>
