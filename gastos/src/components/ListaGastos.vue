<template>
    <h3>Lista gastos</h3>
<ul v-if="gastos.length">
    <li v-for="(gasto,index) in gastos" :key="index">
        {{ gasto.nombre }}: ${{gasto.monto}}
    </li>
</ul>
<p v-else>No hay gastos para mostrar</p>
   </template>
   
   
    <script setup>
      defineProps({
        gastos:{
            type:Array,
            require:true,
        }
      })  
    </script>

    <style scoped></style>