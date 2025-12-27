<script setup>
import { ref, onMounted } from "vue";
import { router } from "@inertiajs/vue3";
import { useToast } from "vue-toastification";
import { useEcho } from "@laravel/echo-vue";
import { Button } from "@/components/ui/button";
import AppHeader from "@/components/AppHeader.vue";
import OrderFormModal from "@/components/OrderFormModal.vue";
import BalanceCards from "@/components/BalanceCards.vue";

const toast = useToast();
const user = ref({});
const assets = ref([]);
const orders = ref([]);
const trades = ref([]);
const orderStatus = {
    1: "OPEN",
    2: "FILLED",
    3: "CANCELLED",
};
const orderForm = ref(false);

const orderFormData = ref({
    symbol: "BTC",
    side: "buy",
    price: 0,
    amount: 0,
});

onMounted(async () => {
    await getProfile();
    await getOrders();
    await getTrades();

    // Pusher
    useEcho(`user.${user.value.id}`, "OrderMatched", async (e) => {
        toast.success("There is a matched order!");
    }).listen();
    useEcho(`user.${user.value.id}`, "UserUpdated", async (e) => {
        await getProfile();
    }).listen();
    useEcho(
        `user.${user.value.id}`,
        ["OrderUpdated", "OrderCreated"],
        async (e) => {
            await getOrders();
        },
    ).listen();
    useEcho(`user.${user.value.id}`, "TradeCreated", async (e) => {
        await getTrades();
    }).listen();
});

async function getProfile() {
    try {
        const response = await axios.get("/api/profile");
        user.value = response.data.data;
        assets.value = response.data.data.assets;
    } catch (error) {
        toast.error(error.response.data.message);
        router.visit("/login");
    }
}

async function createOrder() {
    closeOrderForm();
    try {
        const response = await axios.post("/api/orders", orderFormData.value);
        user.value = response.data.data.user;
        assets.value = response.data.data.user.assets;
        toast.info(response.data.message);
        await getOrders();
        orderFormData.value.price = 0;
        orderFormData.value.amount = 0;
    } catch (error) {
        toast.error(error.response.data.message);
    }
}

async function cancelOrder(id) {
    try {
        const response = await axios.post(`/api/orders/${id}/cancel`);
        user.value = response.data.data.user;
        assets.value = response.data.data.user.assets;
        toast.success(response.data.message);
        await getOrders();
    } catch (error) {
        toast.error(error.response.data.message);
    }
}

async function logout() {
    try {
        const response = await axios.post("/api/logout");
        toast.info(response.data.message);
        localStorage.removeItem("userToken");
        window.location.href = "/login";
    } catch (error) {
        toast.error("Logout failed");
    }
}

async function getOrders() {
    const response = await axios.get("/api/orders");
    orders.value = response.data.data;
}

function openOrderForm() {
    orderForm.value = true;
}

function closeOrderForm() {
    orderForm.value = false;
}

async function getTrades() {
    const response = await axios.get("/api/trades");
    trades.value = response.data.data;
}
</script>

<template>
    <OrderFormModal
        :isOpen="orderForm"
        :formData="orderFormData"
        @close="closeOrderForm"
        @submit="createOrder"
        @update:formData="orderFormData = $event"
    />

    <div class="min-h-screen bg-gray-50">
        <AppHeader
            :user="user"
            @logout="logout"
            @openOrderForm="openOrderForm"
        />

        <!-- Main Content -->
        <main class="max-w-7xl mx-auto py-6 px-4 sm:px-6 lg:px-8">
            <BalanceCards :user="user" :assets="assets" />

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                <!-- Trades History -->
                <div class="rounded-lg border bg-white shadow-sm p-6">
                    <h3 class="text-lg font-semibold mb-4">Trades History</h3>
                    <div class="space-y-4">
                        <div
                            v-for="trade in trades"
                            :key="trade.id"
                            class="flex items-center justify-between p-4 bg-gray-50 rounded-lg"
                        >
                            <div class="flex items-center space-x-3">
                                <div
                                    class="w-8 h-8 rounded-full flex items-center justify-center"
                                    :class="
                                        trade.symbol === 'BTC'
                                            ? 'bg-orange-100'
                                            : 'bg-indigo-100'
                                    "
                                >
                                    <span
                                        class="text-xs font-bold"
                                        :class="
                                            trade.symbol === 'BTC'
                                                ? 'text-orange-600'
                                                : 'text-indigo-600'
                                        "
                                    >
                                        {{ trade.symbol }}
                                    </span>
                                </div>
                                <span class="font-medium">{{
                                    trade.symbol === "BTC"
                                        ? "Bitcoin"
                                        : "Ethereum"
                                }}</span>
                            </div>
                            <div class="text-right">
                                <div
                                    :class="
                                        trade.side === 'buy'
                                            ? 'text-green-600'
                                            : 'text-red-600'
                                    "
                                    class="font-medium"
                                >
                                    {{ trade.side === "buy" ? "+" : "-"
                                    }}{{ trade.amount }}{{ trade.symbol }}
                                </div>
                                <div
                                    :class="
                                        trade.side === 'buy'
                                            ? 'text-red-600'
                                            : 'text-green-600'
                                    "
                                    class="text-sm"
                                >
                                    {{ trade.side === "buy" ? "-" : "+" }}${{
                                        trade.sales
                                    }}
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Orders History -->
                <div class="rounded-lg border bg-white shadow-sm p-6">
                    <h3 class="text-lg font-semibold mb-4">Orders History</h3>
                    <div v-if="orders.length === 0" class="text-center py-8">
                        <div class="text-gray-400 mb-4">
                            <svg
                                class="mx-auto h-12 w-12"
                                fill="none"
                                stroke="currentColor"
                                viewBox="0 0 24 24"
                            >
                                <path
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M9 5H7a2 2 0 00-2 2v10a2 2 0 002 2h8a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"
                                />
                            </svg>
                        </div>
                        <p class="text-lg font-medium text-gray-900 mb-4">
                            No orders yet
                        </p>
                        <Button
                            @click="openOrderForm"
                            class="bg-blue-600 text-white hover:bg-blue-700"
                        >
                            Buy now
                        </Button>
                    </div>

                    <div v-else class="space-y-3">
                        <div
                            v-for="order in orders"
                            :key="order.id"
                            class="flex items-center justify-between p-4 bg-gray-50 rounded-lg"
                        >
                            <div>
                                <div class="font-medium">
                                    {{ order.symbol }}
                                    {{ order.side.toUpperCase() }}
                                </div>
                                <div class="text-sm text-gray-500">
                                    {{ order.amount }} @ ${{ order.price }}
                                </div>
                            </div>
                            <div>
                                <Button
                                    v-if="order.status === 1"
                                    @click="cancelOrder(order.id)"
                                    variant="destructive"
                                    size="sm"
                                >
                                    Cancel
                                </Button>
                                <span
                                    v-else
                                    class="text-sm font-medium text-gray-500"
                                >
                                    {{ orderStatus[order.status] }}
                                </span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>
</template>
