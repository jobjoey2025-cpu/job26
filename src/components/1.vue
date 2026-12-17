<template>
  <q-layout view="lHh Lpr lFf" class="pcb-bg">
    <q-page-container><q-page class="q-pa-sm q-pa-md-md">
        <div class="wrap">
          <header class="head">
            <div>
              <div class="eyebrow">PCB ENGINEERING / INSPECTION DASHBOARD</div>
              <div class="text-h5 text-weight-bold">PCB 檢查與異常分析總覽</div>
              <div class="text-caption text-blue-grey-4">Protel 99 SE · Gerber / Gerbv · GPT / Gemini / Macro</div>
            </div>
            <q-chip dense square color="cyan-9" text-color="cyan-1">DENSE · RWD</q-chip>
          </header>

          <div class="kpis q-mt-sm">
            <q-card v-for="k in kpis" :key="k.label" flat bordered class="panel"><q-card-section class="q-pa-sm">
                <div class="text-caption text-blue-grey-4">{{ k.label }}</div>
                <div class="metric" :class="k.color">{{ k.value }}</div>
                <div class="text-caption text-blue-grey-5">{{ k.note }}</div>
              </q-card-section></q-card>
          </div>

          <div class="cols q-mt-sm">
            <q-card flat bordered class="panel">
              <q-card-section class="panel-title">01 / 檢查工具與能力 <q-badge
                  color="blue-grey-8">TOOLS</q-badge></q-card-section><q-separator dark />
              <q-card-section class="q-pa-sm">
                <div class="tools">
                  <div v-for="g in toolGroups" :key="g.name" class="tool">
                    <div class="tool-name">{{ g.name }}</div>
                    <div v-for="t in g.tasks" :key="t" class="task"><q-icon name="chevron_right" color="cyan-4" />{{ t
                      }}</div>
                  </div>
                </div>
                <div class="note q-mt-sm"><b>其他軟體 SOP｜KiCad .kicad_pcb / Altium PCB</b><br />
                  提供 PCB 原始檔後，可檢查 PAD 中心座標、間距及排列對稱性，以座標分析找出真正不對齊的 PAD，而非只憑視覺猜測。</div>
              </q-card-section>
            </q-card>

            <q-card flat bordered class="panel">
              <q-card-section class="panel-title">02 / 有效違規紀錄 <q-badge
                  color="orange-9">FINDINGS</q-badge></q-card-section><q-separator dark />
              <q-card-section class="q-pa-sm">
                <q-timeline color="cyan-5" layout="dense" class="timeline">
                  <q-timeline-entry v-for="f in findings" :key="f.code + f.title" :title="f.code + ' — ' + f.title"
                    :subtitle="f.detail" :color="f.color" />
                </q-timeline>
                <div class="warn"><q-icon name="warning" /><span>DRC 摘要為 31 筆，但可見 Width 明細為 30 筆；請重新輸出報表確認差異。</span>
                </div>
              </q-card-section>
            </q-card>
          </div>

          <q-card flat bordered class="panel q-mt-sm">
            <q-card-section class="panel-title">
              <div>03 / DRC 報告摘要<div class="text-caption text-blue-grey-5">PCB(M2)1211_7test.DRC · 2026-12-11 15:36
                </div>
              </div><q-chip dense color="deep-orange-10" text-color="orange-2">WIDTH 優先處理</q-chip>
            </q-card-section><q-separator dark />
            <q-card-section class="q-pa-sm">
              <div class="rules">
                <div v-for="r in rules" :key="r.name" class="rule">
                  <div class="text-caption text-blue-grey-4">{{ r.name }}</div>
                  <div class="metric" :class="r.value ? 'text-orange-4' : 'text-positive'">{{ r.value }}</div>
                  <div class="text-caption text-blue-grey-5">{{ r.note }}</div>
                </div>
              </div>
              <div class="note q-mt-sm">Top Layer / Polygon Arc：實際線寬 <b>5 mil</b>，DRC 規則 Min / Max 均為 <b>10
                  mil</b>（僅達規則的 50%，差 5 mil）。違規對象是 Polygon Arc，不可直接當成 PAD 違規。</div>
            </q-card-section>
          </q-card>

          <div class="cols q-mt-sm">
            <q-card flat bordered class="panel">
              <q-card-section class="panel-title">04 / 重複座標（各出現 2 次） <q-badge color="orange-9">10
                  PAIRS</q-badge></q-card-section><q-separator dark />
              <q-card-section class="q-pa-sm"><q-table dense flat dark hide-bottom :rows="duplicates" :columns="colsXY"
                  row-key="id" :pagination="{ rowsPerPage: 10 }" class="tbl">
                  <template v-slot:body-cell-count="p"><q-td :props="p"><q-badge color="orange-9">×
                        {{ p.value }}</q-badge></q-td></template>
                </q-table></q-card-section>
            </q-card>
            <q-card flat bordered class="panel">
              <q-card-section class="panel-title">05 / DRC 處理 SOP <q-badge
                  color="cyan-9">ACTION</q-badge></q-card-section><q-separator dark />
              <q-card-section class="q-pa-sm"><q-stepper v-model="step" vertical flat dark color="cyan-5"
                  class="stepper">
                  <q-step :name="1" title="定位 Polygon Arc" caption="依座標於 Protel 99 SE 定位" :done="step > 1">
                    確認 Top Layer、Polygon 邊界及 Arc 寬度。<q-stepper-navigation><q-btn dense color="cyan-9" label="下一步"
                        @click="step = 2" /></q-stepper-navigation>
                  </q-step>
                  <q-step :name="2" title="確認規則與設計意圖" caption="勿直接批次改成 10 mil" :done="step > 2">
                    檢查 Width Rule 適用範圍，確認 5 mil 是否為刻意設計或 Polygon 產生結果。<q-stepper-navigation><q-btn dense color="cyan-9"
                        label="下一步" @click="step = 3" /><q-btn flat dense label="返回"
                        @click="step = 1" /></q-stepper-navigation>
                  </q-step>
                  <q-step :name="3" title="修正、Rebuild、重跑 DRC" caption="分圖層確認">
                    必要時調整 Polygon / Arc，執行 Polygon Rebuild，再輸出新 DRC 與 Gerber XOR。<q-stepper-navigation><q-btn flat dense
                        label="返回" @click="step = 2" /></q-stepper-navigation>
                  </q-step>
                </q-stepper></q-card-section>
            </q-card>
          </div>

          <q-card flat bordered class="panel q-mt-sm">
            <q-card-section class="panel-title">
              <div>06 / 全部可見 Width 座標（20 個不重複位置）<div class="text-caption text-blue-grey-5">單位 mil · 全部為 Polygon Arc 座標，非
                  PAD 座標
                </div>
              </div>
              <q-input v-model="filter" dense dark outlined color="cyan-5" placeholder="搜尋 X / Y"
                style="max-width:170px"><template v-slot:prepend><q-icon name="search" /></template></q-input>
            </q-card-section><q-separator dark />
            <q-card-section class="q-pa-sm"><q-table dense flat dark :rows="coordinates" :columns="allCols" row-key="id"
                :filter="filter" :pagination="{ rowsPerPage: 10 }" class="tbl">
                <template v-slot:body-cell-count="p"><q-td :props="p"><q-badge
                      :color="p.value === 2 ? 'orange-9' : 'blue-grey-8'">{{ p.value }} 次</q-badge></q-td></template>
              </q-table></q-card-section>
          </q-card>
          <footer>檢查流程：原始 PCB / DRC → Polygon Rebuild → Gerber 分層檢查 → XOR → PAD 座標驗證 → 修正複查</footer>
        </div>
      </q-page></q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'
const step = ref(1)
const filter = ref('')

// 所有可編輯內容集中於 JavaScript 陣列。
const kpis = [
  { label: 'DRC 摘要違規', value: '31', note: '報表摘要數；待核對', color: 'text-orange-4' },
  { label: '可見 Width 明細', value: '30', note: 'Top Layer / Polygon Arc', color: 'text-orange-4' },
  { label: '不重複座標', value: '20', note: '10 個座標各重複 2 次', color: 'text-cyan-3' },
  { label: 'Short / Clearance', value: '0 / 0', note: '本次報告未檢出', color: 'text-positive' }
]
const toolGroups = [
  { name: 'Protel 99 SE / 98', tasks: ['內建 Speed 檢查工具', 'DRC 規則檢查', 'Polygon Rebuild', '短路檢查（ESP）', 'Move Polygon Vertices → 分圖層 Rebuild'] },
  { name: 'Gerber / Gerbv', tasks: ['圖層比對', 'XOR 圖層比對', '人工視覺檢查', '確認 Miss / 未重鋪及 Gerber 偏移'] },
  { name: 'GPT / Gemini / Macro', tasks: ['資料分析與自動化', 'ASCII / BAS 文字分析', 'PAD 座標比對', 'CSV 異常報告', '輸出 Spread / Run DRC / Board Info 文字檔', 'Gemini 廣泛探索；GPT 精準整理'] }
]
const findings = [
  { code: 'ESP', title: '接地錯誤', detail: '回到網路屬性確認接地狀態。', color: 'orange' },
  { code: 'XOR', title: 'Miss / 沒有重鋪', detail: '分圖層檢查 Polygon 是否完成重鋪。', color: 'cyan' },
  { code: 'XOR', title: '中點未對準', detail: '以視覺檢查及座標量測交叉確認。', color: 'cyan' },
  { code: 'XOR', title: 'Gerber 偏移', detail: '檢查圖層原點、輸出及疊圖位置。', color: 'cyan' },
  { code: 'DRC', title: 'Top Layer 線寬不足', detail: '可見 30 筆 Polygon Arc；實際 5 mil，規則 10 mil。', color: 'deep-orange' },
  { code: 'DRC', title: 'PAD 數量（少數）', detail: '需與 PCB 原始檔或 Board Info 比對；本 DRC 未提供缺少 PAD 座標。', color: 'orange' }
]
const rules = [
  { name: 'Broken-Net', value: 0, note: '未檢出' },
  { name: 'Short-Circuit', value: 0, note: '未檢出' },
  { name: 'Clearance', value: 0, note: 'Gap 4.7 mil' },
  { name: 'Width', value: 30, note: '可見明細筆數' }
]
const duplicates = [
  { id: 1, x: '2648.622', y: '2841.870', count: 2 },
  { id: 2, x: '2789.768', y: '2896.535', count: 2 },
  { id: 3, x: '2781.496', y: '2848.064', count: 2 },
  { id: 4, x: '2786.738', y: '2833.661', count: 2 },
  { id: 5, x: '2756.212', y: '2798.509', count: 2 },
  { id: 6, x: '2820.866', y: '2772.964', count: 2 },
  { id: 7, x: '2560.039', y: '2841.870', count: 2 },
  { id: 8, x: '2427.165', y: '2848.064', count: 2 },
  { id: 9, x: '2418.894', y: '2896.536', count: 2 },
  { id: 10, x: '2387.795', y: '2772.964', count: 2 }
]
const coordinates = [
  { id: 1, x: '1224.878', y: '2356.744', count: 1 },
  { id: 2, x: '3063.976', y: '2790.802', count: 1 },
  { id: 3, x: '2894.685', y: '2814.424', count: 1 },
  { id: 4, x: '2761.110', y: '2851.694', count: 1 },
  { id: 5, x: '2741.425', y: '2851.694', count: 1 },
  { id: 6, x: '2648.622', y: '2841.870', count: 2 },
  { id: 7, x: '2789.768', y: '2896.535', count: 2 },
  { id: 8, x: '2781.496', y: '2848.064', count: 2 },
  { id: 9, x: '2786.738', y: '2833.661', count: 2 },
  { id: 10, x: '2756.212', y: '2798.509', count: 2 },
  { id: 11, x: '2820.866', y: '2772.964', count: 2 },
  { id: 12, x: '2560.039', y: '2841.870', count: 2 },
  { id: 13, x: '2465.835', y: '2851.694', count: 1 },
  { id: 14, x: '2427.165', y: '2848.064', count: 2 },
  { id: 15, x: '2418.894', y: '2896.536', count: 2 },
  { id: 16, x: '2452.450', y: '2798.509', count: 1 },
  { id: 17, x: '2421.923', y: '2833.661', count: 1 },
  { id: 18, x: '2446.150', y: '2851.694', count: 1 },
  { id: 19, x: '2243.110', y: '2790.802', count: 1 },
  { id: 20, x: '2387.795', y: '2772.964', count: 2 }
]
const colsXY = [
  { name: 'x', label: 'X (mil)', field: 'x', align: 'left' },
  { name: 'y', label: 'Y (mil)', field: 'y', align: 'left' },
  { name: 'count', label: '次數', field: 'count', align: 'right' }
]
const allCols = [{ name: 'id', label: '#', field: 'id', align: 'left' }, ...colsXY]
</script>

<style>
.pcb-bg {
  min-height: 100vh;
  color: #e4efff;
  background: radial-gradient(ellipse at 12% 0%, #12345a 0, #09182c 44%, #06101e 100%)
}

.wrap {
  max-width: 1440px;
  margin: auto
}

.head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 14px;
  border: 1px solid #24496b;
  border-radius: 10px;
  background: linear-gradient(110deg, #10304f, #08182b)
}

.eyebrow {
  color: #5ddcff;
  font-size: 10px;
  letter-spacing: 2px;
  font-weight: 700
}

.panel {
  background: rgba(9, 25, 44, .96);
  border-color: #24425f !important;
  border-radius: 9px
}

.kpis {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 7px
}

.metric {
  font-size: 25px;
  line-height: 1.15;
  font-weight: 800;
  margin: 3px 0;
  font-variant-numeric: tabular-nums
}

.cols {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px
}

.panel-title {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 9px 11px;
  color: #a9eaff;
  font-size: 13px;
  font-weight: 800
}

.tools {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 7px
}

.tool {
  padding: 8px;
  border: 1px solid #234767;
  border-radius: 7px;
  background: #0b2037;
  min-width: 0
}

.tool-name {
  color: #6fe0ff;
  font-size: 12px;
  font-weight: 800;
  padding-bottom: 5px;
  margin-bottom: 4px;
  border-bottom: 1px solid #24445f
}

.task {
  display: flex;
  align-items: flex-start;
  gap: 3px;
  color: #d2e2f3;
  font-size: 11px;
  line-height: 1.45;
  margin: 3px 0
}

.note {
  padding: 7px 9px;
  border-radius: 6px;
  font-size: 11px;
  line-height: 1.5;
  color: #cce7fa;
  background: #102c46;
  border-left: 3px solid #28c4e8
}

.warn {
  display: flex;
  gap: 7px;
  padding: 7px 9px;
  border-radius: 6px;
  font-size: 11px;
  line-height: 1.5;
  color: #ffd8a8;
  background: #382719;
  border: 1px solid #704820
}

.timeline {
  padding: 0
}

.timeline .q-timeline__content {
  padding-bottom: 5px
}

.timeline .q-timeline__title {
  font-size: 12px;
  font-weight: 700
}

.timeline .q-timeline__subtitle {
  font-size: 10px;
  opacity: .8
}

.rules {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 7px
}

.rule {
  padding: 8px;
  border: 1px solid #254764;
  border-radius: 7px;
  background: #0c2138
}

.tbl {
  background: transparent
}

.tbl th {
  color: #8eddf4;
  font-size: 11px;
  font-weight: 800
}

.tbl td {
  color: #e0ebf8;
  font-size: 11px;
  padding: 4px 8px
}

.stepper {
  background: transparent
}

.stepper .q-stepper__step-inner {
  padding: 4px 0 8px 22px;
  font-size: 11px;
  line-height: 1.5
}

.stepper .q-stepper__title {
  font-size: 12px;
  font-weight: 700
}

.stepper .q-stepper__caption {
  font-size: 10px
}

footer {
  color: #7894ae;
  font-size: 10px;
  text-align: center;
  padding: 9px;
  border-top: 1px solid #1c3852;
  margin-top: 8px
}

@media(max-width:800px) {
  .cols {
    grid-template-columns: 1fr
  }

  .tools {
    grid-template-columns: 1fr
  }
}

@media(max-width:520px) {

  .kpis,
  .rules {
    grid-template-columns: repeat(2, minmax(0, 1fr))
  }

  .head {
    align-items: flex-start
  }

  .head .text-h5 {
    font-size: 19px
  }
}
</style>
