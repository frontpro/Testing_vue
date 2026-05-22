<template>
  <div class="health-card" :class="statusType">
    <h3 class="card-title">{{ title }}</h3>
    <div class="metric-value">{{ value }} <span class="unit">{{ unit }}</span></div>
    <p class="status-label">{{ statusLabel }}</p>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  value: [Number, String],
  unit: String,
  statusLabel: String,
  statusType: String
})
</script>

<style scoped>
.health-card {
  background: #ffffff;
  border-radius: 16px;
  padding: 1.5rem;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
  border-top: 4px solid transparent;
  transition: transform 0.2s;
}
.health-card:hover { 
  transform: translateY(-4px); 
}
.card-title { 
  color: #64748b; 
  font-size: 0.95rem; 
  margin-bottom: 0.5rem; 
}
.metric-value { 
  font-size: 2.2rem; 
  font-weight: 700; 
  color: #0f172a; 
  margin: 0.3rem 0; 
}
.unit { 
  font-size: 1rem; 
  color: #94a3b8; 
  font-weight: 400; 
}
.status-label { 
  margin-top: 0.5rem; 
  font-weight: 600; 
  font-size: 0.9rem; 
}
.good { border-color: #22c55e; }
.warning { border-color: #f59e0b; }
.critical { border-color: #ef4444; }
</style>