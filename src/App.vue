<script setup>
import { ref } from 'vue'

const weight = ref()
const height = ref()
const bmi = ref()
function calculate(){
  bmi.value = weight.value / ((height.value/100)*(height.value/100))
  console.log(bmi.value)
}
</script>

<template>
  <h1>โปรแกรมคำนวณ BMI V1.00</h1>
  กรุณาป้อนน้ำหนัก:
  <input type="text" v-model="weight">
  <br>
  กรุณาป้อนส่วนสูง:
  <input type="text" v-model="height">
  <br>
  <button @click="calculate">คำนวณ</button>

  <h1>{{ bmi }}</h1>
</template>