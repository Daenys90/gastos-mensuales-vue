<template>
<h3>Agregar Gasto</h3>
<form @submit.prevent="agregarGasto">
<input type="text" v-model="nombre" placeholder="Nombre del gasto">
<input type="number" v-model.number="monto" placeholder="Monto">
<button type="submit">Agregar</button>
</form>
</template>

<script setup>
import { ref } from 'vue'

const nombre = ref('')
const monto = ref(0)

const emit = defineEmits(['nuevo-gasto'])

const agregarGasto = () => {
    if(nombre.value && monto.value > 0 ){
        emit('nuevo-gasto', {
            nombre: nombre.value,
            monto: monto.value
        })
        nombre.value = ''
        monto.value = 0
    }
}
</script>

<style scoped>
</style>