<script setup>
import { onMounted, watch, computed, nextTick } from 'vue'

const { expenses } = defineProps(['expenses'])

// Compute total amount of all valid expenses in the time range received to display
const totalAmount = computed(() =>
  expenses
    .filter(e => e.isSaved && e.amount > 0 && e.category)
    .reduce((sum, e) => sum + Number(e.amount), 0)
)

// Map category to colors so it doesn't recolor when adding categories that dont have an entry yet
const categoryColors = {
  Food: '#60A5FA',
  Transportation: '#F472B6',
  Entertainment: '#34D399',
  Shopping: '#818CF8',
  Utilities: '#F87171',
  Other: '#FB923C'
}


// onMounted to load google charts library and draw initial graph once page is loaded
onMounted(() => {
  google.charts.load('current', { packages: ['corechart'] })
  google.charts.setOnLoadCallback(() => {
    drawExpensesChart()
  })
})

// Take the expenses received and render graph sorted by category
function drawExpensesChart() {
  // Filter to only saved expenses with valid amount and category
  const saved = expenses.filter(e => e.isSaved && e.amount > 0 && e.category)

  // If there are no saved expenses, clear the chart and return
  if (saved.length === 0) {
    const chartDiv = document.getElementById('divDonutChart')
    if (chartDiv) chartDiv.innerHTML = ''
    return
  }

  // Needed nextTick because it would throw an error about Container not found when changing time range
  nextTick(() => {
    // Group expenses by category and sum amounts
    const grouped = saved.reduce((sums, e) => {
      sums[e.category] = (sums[e.category] || 0) + Number(e.amount)
      return sums
    }, {})

    // Sort the entries
    const sortedEntries = Object.entries(grouped).sort(([a], [b]) => a.localeCompare(b))

    // Provide data to google charts
    const chartData = google.visualization.arrayToDataTable([
      ['Category', 'Amount'],
      ...sortedEntries
    ])

    // Draw donut chart
    const chart = new google.visualization.PieChart(document.getElementById('divDonutChart'))
    chart.draw(chartData, {
      width: 225,
      height: 225,
      pieHole: 0.5,
      chartArea: { bottom: 5, top: 10, width: '100%', height: '100%' }, // Remove padding around chart, too much excess whitespace
      backgroundColor: 'transparent',
      legend: 'none',
      pieSliceText: 'none',
      colors: sortedEntries.map(([category]) => categoryColors[category] || '#60A5FA') // use the sorted entries map to keep consistent coloring
    })
  })
}

// Watch for changes in expenses prop to redraw the graph, need deep: true to watch nested changes in array of objects
watch(() => expenses, drawExpensesChart, { deep: true })

</script>

<template>
  <div class="graph-content">
    <template v-if="totalAmount > 0">
      <p class="total">Total: ${{ totalAmount.toFixed(2) }}</p>
      <div id="divDonutChart"></div>
    </template>
    <p v-else class="no-data">No expenses yet</p>
  </div>
</template>

<style scoped>
.graph-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  width: 100%;
  max-height: 100%;
  overflow: hidden;
}
#divDonutChart {
  max-width: 100%;
  overflow: hidden;
}
</style>