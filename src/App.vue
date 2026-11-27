<script setup>
import { ref, computed } from 'vue'

const numeroA = ref(0)
const numeroB = ref(0)
const operacao = ref('soma')

const resultado = computed(() => {
  const a = Number(numeroA.value)
  const b = Number(numeroB.value)

  switch (operacao.value) {
    case 'soma':
      return a + b
    case 'subtracao':
      return a - b
    case 'multiplicacao':
      return a * b
    case 'divisao':
      return b !== 0 ? a / b : 'Não é possível dividir por zero'
    default:
      return 0
  }
})
</script>

<template>
  <div class="calculadora">
    <h1>Calculadora Aritmética</h1>

    <div class="campo">
      <label for="numeroA">Primeiro número</label>
      <input id="numeroA" type="number" v-model="numeroA" />
    </div>

    <div class="campo">
      <label for="numeroB">Segundo número</label>
      <input id="numeroB" type="number" v-model="numeroB" />
    </div>

    <div class="campo">
      <label for="operacao">Operação</label>
      <select id="operacao" v-model="operacao">
        <option value="soma">Soma (+)</option>
        <option value="subtracao">Subtração (-)</option>
        <option value="multiplicacao">Multiplicação (×)</option>
        <option value="divisao">Divisão (÷)</option>
      </select>
    </div>

    <div class="resultado">
      Resultado: <strong>{{ resultado }}</strong>
    </div>
  </div>
</template>

<style scoped>
.calculadora {
  max-width: 400px;
  margin: 40px auto;
  padding: 24px;
  border-radius: 12px;
  background-color: #f9f9f9;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  font-family: Arial, sans-serif;
}
.campo {
  margin-bottom: 16px;
  display: flex;
  flex-direction: column;
}
label {
  margin-bottom: 4px;
  font-weight: bold;
}
input,
select {
  padding: 8px;
  border-radius: 6px;
  border: 1px solid #ccc;
  font-size: 16px;
}
.resultado {
  margin-top: 20px;
  font-size: 18px;
  text-align: center;
}
</style>