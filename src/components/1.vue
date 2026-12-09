<template>
  <q-page class="q-pa-md bg-grey-2">
    <div class="q-mx-auto" style="max-width: 1400px">

      <!-- Header -->
      <div class="row items-center justify-between q-mb-md">
        <div>
          <div class="text-h5 text-weight-bold">
            Gerber Layer Table
          </div>
          <div class="text-caption text-grey-7">
            Gerber 附檔名與 Protel PCB 圖層功能對照表
          </div>
        </div>

        <q-btn color="primary" icon="refresh" label="重設篩選" outline @click="resetFilters" />
      </div>

      <!-- Summary -->
      <div class="row q-col-gutter-sm q-mb-md">
        <div v-for="item in summary" :key="item.label" class="col-6 col-sm-4 col-md-2">
          <q-card flat bordered>
            <q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">
                {{ item.label }}
              </div>
              <div class="text-h5 text-weight-bold">
                {{ item.count }}
              </div>
            </q-card-section>
          </q-card>
        </div>
      </div>

      <!-- Search & Filter -->
      <q-card flat bordered class="q-mb-md">
        <q-card-section class="row q-col-gutter-md items-center">

          <div class="col-12 col-md-6">
            <q-input v-model="filter" outlined dense clearable debounce="200" label="搜尋 Gerber / 圖層 / 用途"
              placeholder="例如 G359.GTL、Top Layer、銅箔">
              <template #prepend>
                <q-icon name="search" />
              </template>
            </q-input>
          </div>

          <div class="col-12 col-md-4">
            <q-select v-model="categoryFilter" :options="categoryOptions" outlined dense clearable emit-value
              map-options label="依分類篩選" />
          </div>

          <div class="col-12 col-md-2">
            <q-toggle v-model="pendingOnly" label="僅顯示待確認" color="orange" />
          </div>

        </q-card-section>
      </q-card>

      <!-- Gerber Table -->
      <q-card flat bordered>
        <q-table :rows="filteredRows" :columns="columns" row-key="file" :filter="filter" v-model:pagination="pagination"
          flat bordered separator="cell" :rows-per-page-options="[10, 15, 20, 0]" no-data-label="沒有符合條件的資料"
          table-header-class="bg-grey-3 text-weight-bold">

          <!-- File -->
          <template #body-cell-file="props">
            <q-td :props="props">
              <span class="text-weight-bold text-primary">
                {{ props.row.file }}
              </span>
            </q-td>
          </template>

          <!-- Layer -->
          <template #body-cell-layer="props">
            <q-td :props="props">
              <div class="text-weight-medium">
                {{ props.row.layer }}
              </div>
            </q-td>
          </template>

          <!-- Category -->
          <template #body-cell-category="props">
            <q-td :props="props">
              <q-badge :color="getCategoryColor(props.row.category)" text-color="white" class="q-pa-sm">
                {{ props.row.category }}
              </q-badge>
            </q-td>
          </template>

          <!-- Status -->
          <template #body-cell-status="props">
            <q-td :props="props">
              <q-badge v-if="props.row.pending" color="orange" label="待確認" />
              <q-badge v-else color="positive" label="已定義" />
            </q-td>
          </template>

          <!-- Footer -->
          <template #bottom>
            <div class="row items-center justify-between full-width q-pa-sm">
              <div class="text-caption text-grey-7">
                共 {{ filteredRows.length }} 筆 Gerber 檔案
              </div>
            </div>
          </template>

        </q-table>
      </q-card>

      <!-- Notes -->
      <q-card flat bordered class="q-mt-md">
        <q-card-section>
          <div class="text-subtitle1 text-weight-bold q-mb-sm">
            <q-icon name="info" color="primary" class="q-mr-sm" />
            製程確認事項
          </div>

          <q-list dense separator>
            <q-item>
              <q-item-section avatar>
                <q-icon name="warning" color="orange" />
              </q-item-section>
              <q-item-section>
                <q-item-label>G359.GD1</q-item-label>
                <q-item-label caption>
                  Multi Layer 對應關係尚待確認。
                </q-item-label>
              </q-item-section>
            </q-item>

            <q-item>
              <q-item-section avatar>
                <q-icon name="warning" color="orange" />
              </q-item-section>
              <q-item-section>
                <q-item-label>G359.GG1 / G359.GPT</q-item-label>
                <q-item-label caption>
                  點位與 PAD 資料的實際製程定義尚待確認。
                </q-item-label>
              </q-item-section>
            </q-item>

            <q-item>
              <q-item-section avatar>
                <q-icon name="check_circle" color="positive" />
              </q-item-section>
              <q-item-section>
                <q-item-label>G359.GTL / G359.G1 / G359.G2 / G359.GBL</q-item-label>
                <q-item-label caption>
                  四層 PCB 銅箔資料。
                </q-item-label>
              </q-item-section>
            </q-item>
          </q-list>
        </q-card-section>
      </q-card>

    </div>
  </q-page>
</template>

<script setup>
import { computed, ref } from 'vue'

// =====================================
// Gerber Data
// =====================================

const rows = ref([
  {
    no: 1,
    file: 'G359.GKO',
    layer: 'Keep Out',
    category: '製程輔助層',
    usage: '禁止佈線／設計邊界參考',
    pending: false
  },
  {
    no: 2,
    file: 'G359.GD1',
    layer: 'Multi Layer（待確認）',
    category: '製程輔助層',
    usage: '製程定義待確認',
    pending: true
  },
  {
    no: 2,
    file: 'G359.GG1',
    layer: '點（待確認）',
    category: '製程輔助層',
    usage: '點位資料，製程定義待確認',
    pending: true
  },
  {
    no: 2,
    file: 'G359.GPT',
    layer: 'PAD／點（待確認）',
    category: '製程輔助層',
    usage: 'PAD 與點位資料，製程定義待確認',
    pending: true
  },
  {
    no: 3,
    file: 'G359.GTO',
    layer: 'Top Overlay',
    category: '文字層',
    usage: '頂層元件文字、外框、標示',
    pending: false
  },
  {
    no: 4,
    file: 'G359.GTS',
    layer: 'Top Solder Mask',
    category: '防焊層',
    usage: '頂層防焊開窗',
    pending: false
  },
  {
    no: 5,
    file: 'G359.GTL',
    layer: 'Top Layer',
    category: '銅箔層',
    usage: '頂層銅箔線路',
    pending: false
  },
  {
    no: 6,
    file: 'G359.G1',
    layer: 'Mid Layer 1',
    category: '銅箔層',
    usage: '內層 1 銅箔線路',
    pending: false
  },
  {
    no: 7,
    file: 'G359.G2',
    layer: 'Mid Layer 2',
    category: '銅箔層',
    usage: '內層 2 銅箔線路',
    pending: false
  },
  {
    no: 8,
    file: 'G359.GBL',
    layer: 'Bottom Layer',
    category: '銅箔層',
    usage: '底層銅箔線路',
    pending: false
  },
  {
    no: 9,
    file: 'G359.GBS',
    layer: 'Bottom Solder Mask',
    category: '防焊層',
    usage: '底層防焊開窗',
    pending: false
  },
  {
    no: 10,
    file: 'G359.GBO',
    layer: 'Bottom Overlay',
    category: '文字層',
    usage: '底層元件文字、外框、標示',
    pending: false
  },
  {
    no: '',
    file: 'G359.GTP',
    layer: 'Top Paste',
    category: '錫膏鋼網層',
    usage: '頂層 SMT 錫膏開口',
    pending: false
  },
  {
    no: '',
    file: 'G359.GBP',
    layer: 'Bottom Paste',
    category: '錫膏鋼網層',
    usage: '底層 SMT 錫膏開口',
    pending: false
  }
])

// =====================================
// Table Columns
// =====================================

const columns = [
  {
    name: 'no',
    label: '編號',
    field: 'no',
    align: 'center',
    sortable: true,
    style: 'width: 65px'
  },
  {
    name: 'file',
    label: 'Gerber 檔案',
    field: 'file',
    align: 'left',
    sortable: true
  },
  {
    name: 'layer',
    label: 'Protel 圖層名稱',
    field: 'layer',
    align: 'left',
    sortable: true
  },
  {
    name: 'category',
    label: '分類',
    field: 'category',
    align: 'center',
    sortable: true
  },
  {
    name: 'usage',
    label: '主要用途',
    field: 'usage',
    align: 'left'
  },
  {
    name: 'status',
    label: '確認狀態',
    field: 'pending',
    align: 'center',
    sortable: true
  }
]

// =====================================
// Search & Filter
// =====================================

const filter = ref('')
const categoryFilter = ref(null)
const pendingOnly = ref(false)

const categoryOptions = [
  { label: '製程輔助層', value: '製程輔助層' },
  { label: '銅箔層', value: '銅箔層' },
  { label: '防焊層', value: '防焊層' },
  { label: '文字層', value: '文字層' },
  { label: '錫膏鋼網層', value: '錫膏鋼網層' }
]

const pagination = ref({
  sortBy: 'no',
  descending: false,
  page: 1,
  rowsPerPage: 15
})

const filteredRows = computed(() => {
  return rows.value.filter(row => {
    const matchCategory =
      !categoryFilter.value ||
      row.category === categoryFilter.value

    const matchPending =
      !pendingOnly.value || row.pending

    const keyword = filter.value.toLowerCase().trim()

    const matchKeyword =
      !keyword ||
      [
        row.file,
        row.layer,
        row.category,
        row.usage
      ].some(value =>
        String(value).toLowerCase().includes(keyword)
      )

    return matchCategory && matchPending && matchKeyword
  })
})

// =====================================
// Summary
// =====================================

const summary = computed(() => [
  {
    label: '總檔案數',
    count: rows.value.length
  },
  {
    label: '銅箔層',
    count: rows.value.filter(x => x.category === '銅箔層').length
  },
  {
    label: '防焊層',
    count: rows.value.filter(x => x.category === '防焊層').length
  },
  {
    label: '文字層',
    count: rows.value.filter(x => x.category === '文字層').length
  },
  {
    label: '錫膏鋼網層',
    count: rows.value.filter(x => x.category === '錫膏鋼網層').length
  },
  {
    label: '待確認',
    count: rows.value.filter(x => x.pending).length
  }
])

// =====================================
// Category Color
// =====================================

function getCategoryColor(category) {
  const colors = {
    '製程輔助層': 'grey-7',
    '銅箔層': 'red-7',
    '防焊層': 'green-7',
    '文字層': 'blue-7',
    '錫膏鋼網層': 'purple-7'
  }

  return colors[category] || 'grey'
}

// =====================================
// Reset
// =====================================

function resetFilters() {
  filter.value = ''
  categoryFilter.value = null
  pendingOnly.value = false

  pagination.value.page = 1
}
</script>
