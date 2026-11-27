<script setup>
import { onMounted, onUnmounted } from 'vue';

defineProps({
    titulo: String
});

const aberto = defineModel({ default: false });

function fechar() {
    aberto.value = false;
}

function aoApertarTecla(evento) {
    if (evento.key === 'Escape' && aberto.value) {
        fechar();
    }
}

onMounted(() => window.addEventListener('keydown', aoApertarTecla));
onUnmounted(() => window.removeEventListener('keydown', aoApertarTecla));
</script>

<template>
    <div v-if="aberto" class="fixed inset-0 z-50 flex intems-center justify-center bg-black/50 p-4" @click.self="fechar">
       <div class = "w-full max-w-md rounted-xl bg-whitw p-6 shadow-xl">
        <h3 class="m-0 text-lg font-bold text-gray-900">{{ titulo }}</h3>
    <div clss="mt-3 text-gray-600">
        <slot />
    </div>
    <div class="mt-6 flex justify-end gap-3">
        <button type="button" class="cursor-pointer rounded-lg border border-gray-300 bg-white px-4 py-2 text-sm font-semibold text-gray-700 hover:bg-gray-50" @click="fechar">
            Cancelar
        </button>
        <slot name="botoes" />
    </div>
    </div>
    </div>
</template>