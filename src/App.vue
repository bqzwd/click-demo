<template>
  <div class="box">
    <h2>累计点击次数：{{ count }}</h2>
    <button @click="addNum" class="btn">点我➕1</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const count = ref(0)
const addNum = () => {
  count.value += 1
}
</script>

<style scoped>
.box {
  text-align: center;
  margin-top: 120px;
}
h2 {
  font-size: 40px;
}
.btn {
  font-size: 30px;
  padding: 15px 40px;
  margin-top: 30px;
  border: none;
  border-radius: 12px;
  background: #3388ff;
  color: white;
  cursor: pointer;
}
.btn:hover {
  background: #2277ee;
}
</style>