<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Review demand forecasts and place restocking orders within your budget.</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else-if="orderSuccess">
      <div class="card success-card">
        <div class="success-heading">Order placed successfully!</div>
        <div class="success-details">
          <div class="success-row">
            <span class="success-label">Order Number</span>
            <span class="success-value">{{ orderResult.order_number }}</span>
          </div>
          <div class="success-row">
            <span class="success-label">Expected Delivery</span>
            <span class="success-value">{{ formatDate(orderResult.expected_delivery) }}</span>
          </div>
        </div>
        <div class="success-actions">
          <router-link to="/orders" class="btn btn-primary">View in Orders tab</router-link>
          <button class="btn btn-secondary" @click="resetOrder">Place another order</button>
        </div>
      </div>
    </div>
    <div v-else>
      <!-- Controls -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Restocking Parameters</h3>
        </div>
        <div class="controls-grid">
          <div class="control-group">
            <label class="control-label">
              Budget: {{ formatCurrency(budget) }}
            </label>
            <input
              type="range"
              v-model.number="budget"
              min="0"
              max="500000"
              step="1000"
              class="budget-slider"
            />
            <div class="slider-bounds">
              <span>$0</span>
              <span>$500,000</span>
            </div>
          </div>
          <div class="control-group">
            <label class="control-label">
              Delivery lead time: {{ leadTimeDays }} days
            </label>
            <input
              type="number"
              v-model.number="leadTimeDays"
              min="1"
              max="90"
              class="lead-time-input"
            />
          </div>
        </div>
      </div>

      <!-- Recommended Items -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">
            Recommended Items ({{ selectedItems.length }} selected / {{ enrichedForecasts.length }} total)
          </h3>
        </div>
        <div v-if="enrichedForecasts.length === 0" class="empty-state">
          No items match demand forecasts with available inventory data.
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item Name</th>
                <th>SKU</th>
                <th>Trend</th>
                <th>Forecasted Qty</th>
                <th>Unit Cost</th>
                <th>Total Cost</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="forecast in enrichedForecasts"
                :key="forecast.id"
                :class="{ 'over-budget-row': !isSelected(forecast) }"
              >
                <td>{{ forecast.item_name }}</td>
                <td><strong>{{ forecast.item_sku }}</strong></td>
                <td>
                  <span :class="['badge', forecast.trend]">{{ forecast.trend }}</span>
                </td>
                <td>{{ forecast.forecasted_demand }}</td>
                <td>{{ formatCurrency(forecast.unit_cost) }}</td>
                <td>{{ formatCurrency(forecast.totalCost) }}</td>
                <td>
                  <span v-if="isSelected(forecast)" class="badge success">Selected</span>
                  <span v-else class="over-budget-tag">Over budget</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="table-footer">
          <span class="total-selected">
            Total Selected: <strong>{{ formatCurrency(totalSelectedCost) }}</strong>
          </span>
        </div>
      </div>

      <!-- Place Order -->
      <div class="order-action">
        <button
          class="btn btn-primary"
          :disabled="selectedItems.length === 0 || submitting"
          @click="placeOrder"
        >
          {{ submitting ? 'Placing Order...' : 'Place Order' }}
        </button>
      </div>
      <div v-if="submitError" class="error" style="margin-top: 1rem;">{{ submitError }}</div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

const TREND_PRIORITY = { increasing: 0, stable: 1, decreasing: 2 }

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(50000)
    const leadTimeDays = ref(14)

    const loading = ref(false)
    const error = ref(null)
    const submitting = ref(false)
    const submitError = ref(null)
    const orderSuccess = ref(false)
    const orderResult = ref(null)

    const demandForecasts = ref([])
    const inventoryItems = ref([])

    const inventoryBySku = computed(() => {
      const map = {}
      for (const item of inventoryItems.value) {
        map[item.sku] = item
      }
      return map
    })

    const enrichedForecasts = computed(() => {
      const result = []
      for (const forecast of demandForecasts.value) {
        const inventoryItem = inventoryBySku.value[forecast.item_sku]
        if (!inventoryItem) continue
        const unit_cost = inventoryItem.unit_cost
        if (unit_cost == null) continue
        result.push({
          ...forecast,
          unit_cost,
          totalCost: unit_cost * forecast.forecasted_demand
        })
      }
      result.sort((a, b) => {
        const pa = TREND_PRIORITY[a.trend] ?? 99
        const pb = TREND_PRIORITY[b.trend] ?? 99
        return pa - pb
      })
      return result
    })

    const selectedItems = computed(() => {
      let remaining = budget.value
      const selected = []
      for (const forecast of enrichedForecasts.value) {
        if (remaining >= forecast.totalCost) {
          selected.push(forecast)
          remaining -= forecast.totalCost
        }
      }
      return selected
    })

    const selectedSkus = computed(() => new Set(selectedItems.value.map(i => i.item_sku)))

    const isSelected = (forecast) => selectedSkus.value.has(forecast.item_sku)

    const totalSelectedCost = computed(() =>
      selectedItems.value.reduce((sum, i) => sum + i.totalCost, 0)
    )

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory()
        ])
        demandForecasts.value = forecastsData
        inventoryItems.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load restocking data. Please try again.'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0 || submitting.value) return
      submitting.value = true
      submitError.value = null
      try {
        const result = await api.createRestockingOrder({
          items: selectedItems.value.map(i => ({
            sku: i.item_sku,
            name: i.item_name,
            quantity: i.forecasted_demand,
            unit_price: i.unit_cost
          })),
          total_value: totalSelectedCost.value,
          lead_time_days: leadTimeDays.value
        })
        orderResult.value = result
        orderSuccess.value = true
      } catch (err) {
        submitError.value = 'Failed to place order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    const resetOrder = () => {
      orderSuccess.value = false
      orderResult.value = null
      submitError.value = null
    }

    const formatCurrency = (value) =>
      (value ?? 0).toLocaleString('en-US', {
        style: 'currency',
        currency: 'USD',
        maximumFractionDigits: 0
      })

    const formatDate = (dateStr) => {
      if (!dateStr) return 'N/A'
      const d = new Date(dateStr)
      if (isNaN(d.getTime())) return dateStr
      return d.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
    }

    onMounted(loadData)

    return {
      budget,
      leadTimeDays,
      loading,
      error,
      submitting,
      submitError,
      orderSuccess,
      orderResult,
      enrichedForecasts,
      selectedItems,
      totalSelectedCost,
      isSelected,
      placeOrder,
      resetOrder,
      formatCurrency,
      formatDate
    }
  }
}
</script>

<style scoped>
.restocking {
  padding-bottom: 2rem;
}

.controls-grid {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 2rem;
  align-items: start;
}

@media (max-width: 640px) {
  .controls-grid {
    grid-template-columns: 1fr;
  }
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.control-label {
  font-size: 0.938rem;
  font-weight: 600;
  color: #0f172a;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  height: 6px;
  cursor: pointer;
}

.slider-bounds {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
}

.lead-time-input {
  width: 120px;
  padding: 0.5rem 0.75rem;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 0.938rem;
  color: #0f172a;
  background: #fff;
  outline: none;
  transition: border-color 0.15s;
}

.lead-time-input:focus {
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

.over-budget-row {
  opacity: 0.45;
}

.over-budget-tag {
  display: inline-block;
  padding: 0.25rem 0.625rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  background: #f1f5f9;
  color: #64748b;
  letter-spacing: 0.02em;
}

.table-footer {
  display: flex;
  justify-content: flex-end;
  padding: 0.875rem 0.75rem 0;
  border-top: 1px solid #e2e8f0;
  margin-top: 0.5rem;
}

.total-selected {
  font-size: 0.938rem;
  color: #334155;
}

.total-selected strong {
  color: #0f172a;
}

.order-action {
  display: flex;
  justify-content: flex-end;
  margin-top: 0.5rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.625rem 1.25rem;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  border: none;
  text-decoration: none;
  transition: background 0.2s, opacity 0.2s;
}

.btn-primary {
  background: #2563eb;
  color: #fff;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-secondary {
  background: #f1f5f9;
  color: #334155;
  margin-left: 0.75rem;
}

.btn-secondary:hover {
  background: #e2e8f0;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

.success-card {
  border-left: 4px solid #059669;
}

.success-heading {
  font-size: 1.375rem;
  font-weight: 700;
  color: #065f46;
  margin-bottom: 1.25rem;
}

.success-details {
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
  margin-bottom: 1.5rem;
}

.success-row {
  display: flex;
  gap: 1rem;
  align-items: center;
}

.success-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #64748b;
  min-width: 160px;
}

.success-value {
  font-size: 0.938rem;
  color: #0f172a;
  font-weight: 500;
}

.success-actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}
</style>
