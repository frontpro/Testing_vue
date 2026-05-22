<template>
  <div class="chart-wrapper">
    <h3 class="chart-title">تغير معدل ضربات القلب (آخر 6 قراءات)</h3>
    <Line :data="chartData" :options="chartOptions" />
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { Line } from 'vue-chartjs'
import { Chart as ChartJS, CategoryScale, LinearScale, PointElement, LineElement, Tooltip, Filler } from 'chart.js'

ChartJS.register(CategoryScale, LinearScale, PointElement, LineElement, Tooltip, Filler)

const props = defineProps({
  history: Array
})

const chartData = computed(() => ({
  labels: props.history.map(d => d.time),
  datasets: [{
    label: 'ضربات/دقيقة',
    data: props.history.map(d => d.value),
    borderColor: '#3b82f6',
    backgroundColor: 'rgba(59, 130, 246, 0.15)',
    fill: true,
    tension: 0.4
  }]
}))

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: { legend: { display: false } },
  scales: {
    y: { grid: { color: '#f1f5f9' } },
    x: { grid: { display: false } }
  }
}
</script>

<style scoped>
.chart-wrapper {
  background: #fff;
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
  margin: 2rem 0 1rem;
  height: 320px;
}
.chart-title {
  margin: 0 0 1rem;
  color: #334155;
  font-size: 1rem;
  text-align: right;
}
</style>