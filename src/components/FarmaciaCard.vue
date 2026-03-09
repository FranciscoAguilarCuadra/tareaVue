<script setup>
defineProps({
  farmacia: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="card-farmacia">
    <p><strong>{{ farmacia.local_nombre }}</strong></p>
    <p>Dirección: {{ farmacia.local_direccion }}</p>
    <p>Hora apertura: {{ farmacia.funcionamiento_hora_apertura }}</p>
    <p>Hora cierre: {{ farmacia.funcionamiento_hora_cierre }}</p>
  </div>
</template>

<style scoped>
.card-farmacia {
  width: 300px;
  height: 200px;
  text-align: center;
  border-radius: 15px;
  margin: 10px;
  background-color: white;
  padding: 10px;
  border-left: 6px solid greenyellow;
  display: flex;
  flex-direction: column;
}
</style>