<template>
  <div class="dashboard">
    <header>
      <h1>🩺 Health-Metric Dashboard</h1>
      <p class="subtitle">لوحة مؤشرات صحية حية</p>
      <span v-if="lastUpdated" class="update-info">آخر تحديث: {{ lastUpdated }}</span>
    </header>

    <div v-if="loading" class="loading">⏳ جاري التحميل...</div>
    <div v-else-if="error" class="error">⚠️ {{ error }}</div>

    <template v-else>
      <div class="grid">
        <HealthCard
          v-for="item in metrics"
          :key="item.id"
          :title="item.name"
          :value="item.value"
          :unit="item.unit"
          :status-label="item.status"
          :status-type="item.statusType"
        />
      </div>

      <MetricChart :history="heartRateHistory" />

      <div class="actions">
        <button @click="manualRefresh" :disabled="loading" class="refresh-btn">
          {{ loading ? 'تحديث...' : '🔄 تحديث يدوي' }}
        </button>
        <span class="auto-badge">🔁 تحديث تلقائي كل 30 ثانية</span>
      </div>
    </template>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import HealthCard from './components/HealthCard.vue'
import MetricChart from './components/MetricChart.vue'

const metrics = ref([])
const heartRateHistory = ref([])
const loading = ref(false)
const error = ref(null)
const lastUpdated = ref('')

const fetchData = async () => {
  loading.value = true
  error.value = null
  
  try {
    // محاكاة API (يمكن استبدالها برابط حقيقي)
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    metrics.value = [
      { id: 1, name: 'معدل ضربات القلب', value: 72, unit: 'bpm', status: 'طبيعي', statusType: 'good' },
      { id: 2, name: 'السعرات المحروقة', value: 450, unit: 'kcal', status: 'جيد', statusType: 'good' },
      { id: 3, name: 'جودة النوم', value: 7.5, unit: 'ساعات', status: 'مقبول', statusType: 'warning' },
      { id: 4, name: 'ضغط الدم', value: '120/80', unit: 'mmHg', status: 'طبيعي', statusType: 'good' }
    ]

    const now = new Date()
    heartRateHistory.value = [
      { time: `${now.getHours()}:${String(now.getMinutes()-5).padStart(2,'0')}`, value: 68 },
      { time: `${now.getHours()}:${String(now.getMinutes()-4).padStart(2,'0')}`, value: 71 },
      { time: `${now.getHours()}:${String(now.getMinutes()-3).padStart(2,'0')}`, value: 69 },
      { time: `${now.getHours()}:${String(now.getMinutes()-2).padStart(2,'0')}`, value: 74 },
      { time: `${now.getHours()}:${String(now.getMinutes()-1).padStart(2,'0')}`, value: 70 },
      { time: `${now.getHours()}:${String(now.getMinutes()).padStart(2,'0')}`, value: 72 }
    ]

    lastUpdated.value = now.toLocaleTimeString('ar-EG')
  } catch (err) {
    error.value = 'فشل تحميل البيانات'
  } finally {
    loading.value = false
  }
}

const manualRefresh = () => fetchData()

let autoInterval = null

onMounted(async () => {
  await fetchData()
  autoInterval = setInterval(fetchData, 30000)
})

onUnmounted(() => clearInterval(autoInterval))
</script>

<style>
:root { font-family: system-ui, -apple-system, sans-serif; }
body { margin: 0; background: #f8fafc; direction: rtl; }
.dashboard { max-width: 960px; margin: 2rem auto; padding: 0 1rem; text-align: center; }
header h1 { margin: 0; color: #0f172a; font-size: 1.8rem; }
.subtitle { color: #64748b; margin-top: 0.3rem; }
.update-info { display: inline-block; margin-top: 0.5rem; font-size: 0.85rem; color: #64748b; background: #f1f5f9; padding: 0.3rem 0.8rem; border-radius: 20px; }
/* إعداد افتراضي للشاشات الصغيرة: كرت واحد فقط */
.grid { 
  display: grid; 
  grid-template-columns: 1fr; 
  gap: 1.5rem; 
  margin: 1.5rem 0; 
}

/* للشاشات الكبيرة (عرض أكثر من 600 بكسل): كرتين في الصف */
@media (min-width: 600px) {
  .grid {
    grid-template-columns: repeat(2, 1fr); 
  }
}
.actions { display: flex; justify-content: center; align-items: center; gap: 1rem; margin-top: 1rem; flex-wrap: wrap; }
.refresh-btn { padding: 0.8rem 1.8rem; background: #3b82f6; color: #fff; border: none; border-radius: 10px; font-size: 1rem; cursor: pointer; }
.refresh-btn:hover:not(:disabled) { background: #2563eb; }
.refresh-btn:disabled { background: #94a3b8; cursor: not-allowed; }
.auto-badge { font-size: 0.85rem; color: #10b981; background: #ecfdf5; padding: 0.4rem 0.8rem; border-radius: 20px; }
.loading { padding: 2rem; color: #3b82f6; font-weight: 500; }
.error { padding: 1rem; background: #fee2e2; color: #991b1b; border-radius: 8px; }
</style>