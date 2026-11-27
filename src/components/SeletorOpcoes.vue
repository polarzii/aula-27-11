<script setup>
defineProps({
    opcoes: Array
});

const escolhido = defineModel();
</script>

<template>
    <div class="flex flex-wrap gap-2">
        <button
            v-for="opcao in opcoes"
            :key="opcao.valor"
            type="button"
            @click="escolhido = opcao.valor"
            class="cursor-pointer rounded-lg border px-4 py-2 text-sm font-semibold transition"
            :class="escolhido === opcao.valor
                ? 'border-blue-600 bg-blue-600 text-white'
                : 'border-gray-300 bg-white text-gray-700 hover:bg-gray-50'"
        >
            {{ opcao.nome }}
        </button>
    </div>
</template>
