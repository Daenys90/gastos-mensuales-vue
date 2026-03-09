<template>
<div>
    <h3>Resumen gastos</h3>
    <p><strong>Presupuesto:</strong>${{ presupuesto }}</p>
    <p><strong>Total gastado:</strong>${{ totalGastos }}</p>
    <p :style="{ color: restante < 0 ? 'red' : 'green'}"><strong>Restante:</strong>${{ restante }}</p>
</div>
</template>

<script setup>
import { computed } from 'vue';

   const props = defineProps({
        presupuesto: {
            type: Number,
            required: true
        },
        gastos: {
            type: Array,
            required: true
        }
    })

    const totalGastos = computed(() => {
        return props.gastos.reduce((acc, gasto) => acc + gasto.monto, 0)
    })

    const restante = computed(() => {
        return props.presupuesto - totalGastos.value
    })
</script>

<style scoped></style>