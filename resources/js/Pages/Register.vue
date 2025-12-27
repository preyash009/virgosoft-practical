<script setup>
import { ref } from "vue";
import { router } from "@inertiajs/vue3";
import { useToast } from "vue-toastification";
import { Button } from "@/components/ui/button";
import { Card } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";

const toast = useToast();

const formData = ref({
    email: "",
    password: "",
    password_confirmation: "",
});

async function submit() {
    try {
        const response = await axios.post("/api/register", formData.value);
        toast.success(response.data.message);
        router.visit("/login");
    } catch (error) {
        toast.error(error.response.data.message);
    }
}
</script>

<template>
    <div class="flex min-h-screen items-center justify-center bg-gray-50 px-4">
        <Card class="w-full max-w-md p-6">
            <div class="flex flex-col items-center space-y-6">
                <div
                    class="flex h-16 w-16 items-center justify-center rounded-full bg-blue-100"
                >
                    <svg
                        class="h-8 w-8 text-blue-600"
                        fill="none"
                        stroke="currentColor"
                        viewBox="0 0 24 24"
                    >
                        <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            stroke-width="2"
                            d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"
                        ></path>
                    </svg>
                </div>

                <h1 class="text-2xl font-bold text-gray-900">
                    Create an Account
                </h1>

                <form @submit.prevent="submit" class="w-full space-y-4">
                    <div class="space-y-2">
                        <Label for="email">Email</Label>
                        <Input
                            id="email"
                            v-model="formData.email"
                            type="email"
                            placeholder="Enter your email"
                            required
                        />
                    </div>

                    <div class="space-y-2">
                        <Label for="password">Password</Label>
                        <Input
                            id="password"
                            v-model="formData.password"
                            type="password"
                            placeholder="Enter your password"
                            required
                        />
                    </div>

                    <div class="space-y-2">
                        <Label for="password_confirmation"
                            >Confirm Password</Label
                        >
                        <Input
                            id="password_confirmation"
                            v-model="formData.password_confirmation"
                            type="password"
                            placeholder="Confirm your password"
                            required
                        />
                    </div>

                    <Button type="submit" class="w-full bg-blue-600 text-white hover:bg-blue-700"> Register </Button>

                    <div class="text-center">
                        <a
                            href="/login"
                            class="text-sm text-blue-600 hover:text-blue-500"
                        >
                            Login here
                        </a>
                    </div>
                </form>
            </div>
        </Card>
    </div>
</template>
