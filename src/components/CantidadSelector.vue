<script setup>
defineProps({
  modelValue: {
    type: [String, Number],
    required: true
  }
})

const emit = defineEmits(['update:modelValue'])

const actualizarCantidad = (event) => {
  emit('update:modelValue', Number(event.target.value))
}
</script>

<template>
  <div class="radio-buttons">
    <p><strong> Cantidad de farmacias</strong></p>

    <label>
      <input
        type="radio"
        value="10"
        :checked="modelValue === 10"
        @change="actualizarCantidad"
      />
      10
    </label>

    <label>
      <input
        type="radio"
        value="15"
        :checked="modelValue === 15"
        @change="actualizarCantidad"
      />
      15
    </label>

    <label>
      <input
        type="radio"
        value="20"
        :checked="modelValue === 20"
        @change="actualizarCantidad"
      />
      20
    </label>
  </div>
</template>

<style scoped>
.radio-buttons {
  padding: 20px;
  display: flex;
  text-align: center;
  align-items: center;
}
label {
  margin-right: 12px;
}
</style>