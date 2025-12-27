<script setup>
import { ref } from "vue";
import { useToast } from "vue-toastification";
import { Button } from "@/components/ui/button";
import { Card } from "@/components/ui/card";
import { Label } from "@/components/ui/label";
import { Input } from "@/components/ui/input";

const toast = useToast();

const formData = ref({
    email: "",
    password: "",
});

async function submit() {
    try {
        const response = await axios.post(
            "/api/login",
            {
                email: formData.value.email,
                password: formData.value.password,
            },
            {
                headers: {
                    "Content-Type": "application/json",
                    Accept: "application/json",
                },
            },
        );
        const token = response.data.data.token;
        localStorage.setItem("userToken", token);
        toast.success(response.data.message);
        window.location.href = "/";
    } catch (error) {
        console.error("Login error:", error.response?.data);

        toast.error(error.response?.data?.message || "Login failed");
    }
}
</script>

<template>
    <div class="flex min-h-screen items-center justify-center bg-gray-50 px-4">
        <Card class="w-full max-w-md p-6">
            <div class="flex flex-col items-center space-y-6">
                <h1 class="text-2xl font-bold text-gray-900">Login</h1>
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

                    <Button type="submit" class="w-full bg-blue-600 text-white hover:bg-blue-700"> Sign In </Button>

                    <div class="text-center">
                        <a
                            href="/register"
                            class="text-sm text-blue-600 hover:text-blue-500"
                        >
                            Create an Account
                        </a>
                    </div>
                </form>
            </div>
        </Card>
    </div>
</template>
