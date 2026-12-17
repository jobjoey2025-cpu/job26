<template>
  <q-page class="keyboard-page q-pa-md">
    <div class="keyboard-container">

      <!-- Header -->
      <div class="row items-center justify-between q-mb-lg">
        <div>
          <div class="text-h5 text-weight-bold">
            AutoHotkey Keyboard Map
          </div>
          <div class="text-caption text-grey-7">
            Protel 98 / Protel 99 SE
          </div>
        </div>

        <q-badge color="primary" label="AHK v2" />
      </div>

      <!-- Statistics -->
      <div class="row q-col-gutter-sm q-mb-md">

        <div class="col-4">
          <q-card flat bordered class="stat-card">
            <div class="text-caption text-grey-7">Total Keys</div>
            <div class="text-h5 text-weight-bold">
              {{ keys.length }}
            </div>
          </q-card>
        </div>

        <div class="col-4">
          <q-card flat bordered class="stat-card">
            <div class="text-caption text-grey-7">AHK Custom</div>
            <div class="text-h5 text-primary text-weight-bold">
              {{ customCount }}
            </div>
          </q-card>
        </div>

        <div class="col-4">
          <q-card flat bordered class="stat-card">
            <div class="text-caption text-grey-7">Pending</div>
            <div class="text-h5 text-orange text-weight-bold">
              {{ pendingCount }}
            </div>
          </q-card>
        </div>

      </div>

      <!-- Legend -->
      <q-card flat bordered class="q-pa-md q-mb-md">
        <div class="row items-center q-gutter-md">

          <div class="row items-center q-gutter-xs">
            <span class="legend-key custom"></span>
            <span class="text-caption">AHK 自訂</span>
          </div>

          <div class="row items-center q-gutter-xs">
            <span class="legend-key normal"></span>
            <span class="text-caption">一般按鍵</span>
          </div>

          <div class="row items-center q-gutter-xs">
            <span class="legend-key pending"></span>
            <span class="text-caption">待確認</span>
          </div>

        </div>
      </q-card>

      <!-- Keyboard Layout -->
      <q-card flat bordered class="q-pa-md">

        <div class="text-subtitle1 text-weight-bold q-mb-md">
          Keyboard Layout
        </div>

        <div class="keyboard-grid">

          <div v-for="key in keys" :key="key.id" class="key-slot">

            <q-btn v-if="key.label" unelevated no-caps class="key-button" :class="[
              `key-${key.type}`,
              {
                'key-active': selected?.id === key.id
              }
            ]" @click="selectKey(key)">

              <div class="column items-center justify-center">

                <div class="key-label">
                  {{ key.label }}
                </div>

                <div v-if="key.command" class="key-command">
                  {{ key.command }}
                </div>

              </div>

            </q-btn>

          </div>

        </div>

      </q-card>

      <!-- Key Information -->
      <q-card v-if="selected" flat bordered class="q-mt-md q-pa-md">

        <div class="row items-center justify-between">

          <div class="text-subtitle1 text-weight-bold">
            Key Information
          </div>

          <q-badge :color="badgeColor(selected.type)" :label="typeName(selected.type)" />

        </div>

        <q-separator class="q-my-md" />

        <div class="row q-col-gutter-md">

          <div class="col-6">
            <div class="text-caption text-grey-7">Key Label</div>
            <div class="text-subtitle1 text-weight-bold">
              {{ selected.label }}
            </div>
          </div>

          <div class="col-6">
            <div class="text-caption text-grey-7">Key Code</div>
            <div class="text-subtitle1 text-weight-bold">
              {{ selected.code || 'N/A' }}
            </div>
          </div>

          <div class="col-6">
            <div class="text-caption text-grey-7">AHK Command</div>
            <div class="text-body1">
              {{ selected.command || '一般按鍵' }}
            </div>
          </div>

          <div class="col-6">
            <div class="text-caption text-grey-7">Function</div>
            <div class="text-body1">
              {{ selected.description || '待補充' }}
            </div>
          </div>

        </div>

        <q-separator class="q-my-md" />

        <div class="row justify-end">
          <q-btn flat dense color="grey-7" label="Clear Selection" icon="close" @click="selected = null" />
        </div>

      </q-card>

      <!-- Footer -->
      <div class="text-caption text-grey-7 text-center q-mt-lg">
        AutoHotkey Keyboard Configuration
        <br>
        Protel 98 / 99 SE
      </div>
    </div>
    <hr>
    <br><br><br>
    <!-- ------------ -->
  </q-page>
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
import { ref, computed } from 'vue'

// ========================================
// Selected Key
// ========================================

const selected = ref(null)

// ========================================
// Keyboard Data
// 4 Columns x 6 Rows
// ========================================

const keys = ref([

  // Row 1
  {
    id: 1,
    label: 'Esc',
    command: 'R Click',
    code: 'Escape',
    type: 'custom',
    description: '滑鼠右鍵替代操作'
  },
  {
    id: 2,
    label: 'Tab',
    command: '',
    code: 'Tab',
    type: 'normal',
    description: 'Tab 鍵'
  },
  {
    id: 3,
    label: 'op',
    command: 'Layer',
    code: 'op',
    type: 'custom',
    description: '圖層操作'
  },
  {
    id: 4,
    label: 'eet',
    command: 'Select',
    code: 'eet',
    type: 'custom',
    description: '單一選取'
  },

  // Row 2
  {
    id: 5,
    label: 'NumLock',
    command: '',
    code: 'NumLock',
    type: 'custom',
    description: 'NumLock 自訂操作'
  },
  {
    id: 6,
    label: 'el',
    command: '',
    code: 'Delete',
    type: 'custom',
    description: '刪除物件'
  },
  {
    id: 7,
    label: 'eea',
    command: 'Deselect',
    code: 'eea',
    type: 'custom',
    description: '全部取消選取'
  },
  {
    id: 8,
    label: '←',
    command: '',
    code: 'Left',
    type: 'normal',
    description: '方向左鍵'
  },

  // Row 3
  {
    id: 9,
    label: 'Home',
    command: '',
    code: 'Home',
    type: 'normal',
    description: 'Home 定位'
  },
  // {
  //   id: 10,
  //   label: 'el',
  //   command: 'Delete',
  //   code: 'el',
  //   type: 'custom',
  //   description: '刪除物件'
  //},

  {
    id: 10,
    label: 'shift + Up',
    command: '小放大',
    code: 'shift + Up',
    type: 'custom',
    description: '小放大'
  },
  {
    id: 11,
    label: 'up P',
    command: 'Page Up',
    code: 'Up',
    type: 'custom',
    description: 'Page Up 縮放操作'
  },
  {
    id: 12,
    label: '+',
    command: '',
    code: 'NumpadAdd',
    type: 'normal',
    description: '數字鍵盤加號'
  },

  // Row 4
  {
    id: 13,
    label: '←',
    command: '',
    code: 'Left',
    type: 'normal',
    description: '方向左鍵'
  },
  {
    id: 14,
    label: 'NumpadClear',
    command: 'NumLock ?',
    code: 'NumpadClear',
    type: 'pending',
    description: 'NumpadClear / NumLock 對應關係待確認'
  },
  {
    id: 15,
    label: '→',
    command: '',
    code: 'Right',
    type: 'normal',
    description: '方向右鍵'
  },
  {
    id: 16,
    label: '-',
    command: '',
    code: 'NumpadSub',
    type: 'normal',
    description: '數字鍵盤減號'
  },

  // Row 5
  {
    id: 17,
    label: 'End',
    command: 'Refresh',
    code: 'End',
    type: 'custom',
    description: '畫面 Refresh'
  },
  // {
  //   id: 18,
  //   label: '↓',
  //   command: '',
  //   code: 'Down',
  //   type: 'normal',
  //   description: '方向下鍵'
  // },
  {
    id: 18,
    label: 'shift + Down',
    command: '小縮小',
    code: 'scale',
    type: 'custom',
    description: '小縮小'
  },
  {
    id: 19,
    label: 'down P',
    command: 'Page Down',
    code: 'Down',
    type: 'custom',
    description: 'Page Down 縮放操作'
  },
  {
    id: 20,
    label: 'Enter',
    command: '',
    code: 'Enter',
    type: 'normal',
    description: '確認 / Enter'
  },

  // Row 6
  {
    id: 21,
    label: 'Ins',
    command: '',
    code: 'Insert',
    type: 'normal',
    description: 'Insert 鍵'
  },
  {
    id: 22,
    label: '00',
    command: '',
    code: 'Numpad0',
    type: 'normal',
    description: '數字鍵盤 00'
  },
  {
    id: 23,
    label: 'Del',
    command: '',
    code: 'Delete',
    type: 'normal',
    description: 'Delete 鍵'
  },
  {
    id: 24,
    label: '',
    command: '',
    code: '',
    type: 'normal',
    description: ''
  }

])

// ========================================
// Statistics
// ========================================

const customCount = computed(() =>
  keys.value.filter(key => key.type === 'custom').length
)

const pendingCount = computed(() =>
  keys.value.filter(key => key.type === 'pending').length
)

// ========================================
// Select Key
// ========================================

function selectKey(key) {
  selected.value = key
}

// ========================================
// Badge Color
// ========================================

function badgeColor(type) {
  const colors = {
    custom: 'primary',
    normal: 'grey-7',
    pending: 'orange'
  }

  return colors[type] || 'grey'
}

// ========================================
// Type Name
// ========================================

function typeName(type) {
  const names = {
    custom: 'AHK 自訂快捷鍵',
    normal: '一般鍵盤按鍵',
    pending: '待確認'
  }

  return names[type] || 'Unknown'
}



// -----------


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

<style scoped>
/* ========================================
   Page
======================================== */

.keyboard-page {
  background: #f3f4f6;
  min-height: 100%;
}

.keyboard-container {
  max-width: 1000px;
  margin: 0 auto;
}

/* ========================================
   Statistics
======================================== */

.stat-card {
  padding: 12px;
  border-radius: 8px;
  background: white;
}

/* ========================================
   Legend
======================================== */

.legend-key {
  width: 18px;
  height: 18px;
  display: inline-block;
  border-radius: 4px;
}

.legend-key.custom {
  background: #1976d2;
}

.legend-key.normal {
  background: #ffffff;
  border: 1px solid #bdbdbd;
}

.legend-key.pending {
  background: #fff3e0;
  border: 1px dashed #ef6c00;
}

/* ========================================
   Keyboard Grid
======================================== */

.keyboard-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
}

.key-slot {
  min-width: 0;
}

/* ========================================
   Key Button
======================================== */

.key-button {
  width: 100%;
  min-height: 85px;
  border-radius: 9px;
  transition: all 0.15s ease;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.08);
}

.key-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.16);
}

/* ========================================
   Key Types
======================================== */

.key-custom {
  background: #1976d2;
  color: white;
}

.key-normal {
  background: #ffffff;
  color: #333333;
  border: 1px solid #bdbdbd;
}

.key-pending {
  background: #fff3e0;
  color: #e65100;
  border: 1px dashed #ef6c00;
}

/* ========================================
   Active Key
======================================== */

.key-active {
  outline: 3px solid #ff9800;
  outline-offset: 2px;
}

/* ========================================
   Key Text
======================================== */

.key-label {
  font-size: 18px;
  font-weight: 700;
  line-height: 1.3;
}

.key-command {
  font-size: 11px;
  margin-top: 5px;
  opacity: 0.85;
}

/* ========================================
   Responsive
======================================== */

@media (max-width: 600px) {

  .keyboard-page {
    padding: 10px;
  }

  .keyboard-grid {
    gap: 7px;
  }

  .key-button {
    min-height: 68px;
  }

  .key-label {
    font-size: 14px;
  }

  .key-command {
    font-size: 9px;
  }

  .stat-card {
    padding: 8px;
  }

}
</style>
