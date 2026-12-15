<script setup>
import { ref } from 'vue'

const weight = ref(null)
const height = ref(null)
const bmi = ref(null)

function calculate() {
  // ตรวจสอบว่ากรอกข้อมูลครบและมากกว่า 0 หรือไม่
  if (!weight.value || !height.value || weight.value <= 0 || height.value <= 0) {
    alert('กรุณากรอกน้ำหนักและส่วนสูงให้ถูกต้อง')
    bmi.value = null
    return
  }

  const heightInMeters = height.value / 100
  const result = weight.value / (heightInMeters * heightInMeters)
  
  // ปัดเศษให้เหลือทศนิยม 2 ตำแหน่ง
  bmi.value = result.toFixed(2)
  console.log(bmi.value)
}
</script>

<template>
  <h1>โปรแกรมคำนวณ BMI V1.00</h1>
  
  <label>กรุณาป้อนน้ำหนัก (กก.): </label>
  <input type="number" v-model.number="weight" placeholder="เช่น 60">
  <br><br>
  
  <label>กรุณาป้อนส่วนสูง (ซม.): </label>
  <input type="number" v-model.number="height" placeholder="เช่น 170">
  <br><br>
  
  <button @click="calculate">คำนวณ</button>

  <!-- แสดงผลลัพธ์เฉพาะเมื่อมีค่า bmi แล้ว -->
  <h1 v-if="bmi">ค่า BMI ของคุณคือ: {{ bmi }}</h1>
</template>