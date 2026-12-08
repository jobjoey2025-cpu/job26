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
    label: '/',
    command: '',
    code: 'NumpadDiv',
    type: 'normal',
    description: '數字鍵盤除號'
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
  {
    id: 10,
    label: 'el',
    command: 'Delete',
    code: 'el',
    type: 'custom',
    description: '刪除物件'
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
  {
    id: 18,
    label: '↓',
    command: '',
    code: 'Down',
    type: 'normal',
    description: '方向下鍵'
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
