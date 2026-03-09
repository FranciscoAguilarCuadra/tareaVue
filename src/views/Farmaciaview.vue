<script setup>
import { ref, onMounted } from "vue"
import FarmaciaCard from "../components/FarmaciaCard.vue"
import CantidadSelector from "../components/CantidadSelector.vue"

const farmacias = ref([])
const cantidad = ref(10)

const call = async () => {
  try {
    const response = await fetch("https://midas.minsal.cl/farmacia_v2/WS/getLocalesTurnos.php")
    const data = await response.json()
    farmacias.value = data
  } catch (error) {
    console.log("Ha ocurrido un error", error)
  }
}

onMounted(call)
</script>

<template>
  <nav class="nav">
    <div class="titulo">
      <h2>Farmacias de turno</h2>
      
    </div>
    <CantidadSelector v-model="cantidad" />
  </nav>

  

  <div class="container">
    <FarmaciaCard
      v-for="farmacia in farmacias.slice(0, cantidad)"
      :key="farmacia.local_id"
      :farmacia="farmacia"
    />
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
}

.nav{
    background-color: rgb(6, 131, 6);
    display: flex;
    align-items: center;
    justify-content: space-around;
}

h2 {
  margin: 0;
}
</style>