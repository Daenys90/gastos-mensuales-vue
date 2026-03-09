<template>
  <h1>Calculadora de gastos mensuales</h1>
  <label>Ingresar presupuesto mensual:
    <input type="number" v-model.number="presupuesto">
  </label>
  <br><br><br>
  <GastoForm @nuevo-gasto="agregarGasto" />
  <ListaGastos :gastos="gastos" />
  <ResumenGastos :presupuesto="presupuesto" :gastos="gastos" />
</template>


<script setup>
import { ref } from 'vue'
import GastoForm from './components/GastoForm.vue';
import ListaGastos from './components/ListaGastos.vue';
import ResumenGastos from './components/ResumenGastos.vue';

const presupuesto = ref(0)
const gastos = ref([])

const agregarGasto = (gasto) => {
  gastos.value.push(gasto)
}

</script>
<style scoped></style>
