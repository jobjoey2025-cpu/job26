<template>
  <q-layout view="lHh Lpr lFf" class="report-layout">
    <q-page-container>
      <q-page class="report-page">
        <div class="report-shell">
          <!-- Header -->
          <header class="hero">
            <div class="hero-top">
              <div>
                <div class="eyebrow">ENGINEERING WORK REPORT</div>
                <h1>2026 年 11–12 月工作月報</h1>
                <p class="hero-subtitle">工作成果彙整・專案進度・技術分類</p>
              </div>
              <q-chip color="white" text-color="primary" icon="event" class="period-chip">
                2026/11/11 — 12/17
              </q-chip>
            </div>
            <div class="hero-bottom">
              <div class="hero-meta">
                <span>主要專案</span>
                <strong>崑山德朋電子 Q20261028005</strong>
              </div>
              <div class="hero-meta">
                <span>主要工作方向</span>
                <strong>PCB 設計｜高頻量測｜機構治具</strong>
              </div>
            </div>
          </header>

          <!-- KPI -->
          <section class="kpi-grid">
            <q-card flat bordered class="kpi-card">
              <q-card-section>
                <div class="kpi-label">工作紀錄期間</div>
                <div class="kpi-value">37<span>天</span></div>
                <div class="kpi-note">依日誌日期區間計算</div>
              </q-card-section>
            </q-card>
            <q-card flat bordered class="kpi-card">
              <q-card-section>
                <div class="kpi-label">工作大項</div>
                <div class="kpi-value">05<span>類</span></div>
                <div class="kpi-note">依工作內容歸納</div>
              </q-card-section>
            </q-card>
            <q-card flat bordered class="kpi-card">
              <q-card-section>
                <div class="kpi-label">主要專案</div>
                <div class="kpi-value">04<span>項</span></div>
                <div class="kpi-note">PCB、治具、面板、3D</div>
              </q-card-section>
            </q-card>
            <q-card flat bordered class="kpi-card">
              <q-card-section>
                <div class="kpi-label">核心成果</div>
                <div class="kpi-value">V1<span>版</span></div>
                <div class="kpi-note">PCIe M.2 PCB 初版設計</div>
              </q-card-section>
            </q-card>
          </section>

          <!-- Executive summary -->
          <section class="section-block">
            <div class="section-heading">
              <div>
                <div class="section-kicker">01 / OVERVIEW</div>
                <h2>工作總覽</h2>
              </div>
              <q-badge color="primary" outline>主管摘要</q-badge>
            </div>
            <q-card flat bordered class="summary-card">
              <q-card-section>
                本期間工作由技術研究逐步轉入實際設計與問題分析，重點涵蓋 PCIe M.2 PCB
                設計與修正、高頻量測規格研究、3D 機構及裸線治具優化，以及面板加工製程評估。
                已完成 PCIe M.2 PCB V1 初版繪製與部分問題修正，並建立 PCB 圖面檢查及異常分析流程。
              </q-card-section>
            </q-card>
            <div class="category-grid">
              <q-card v-for="item in categories" :key="item.id" flat bordered class="category-card">
                <q-card-section>
                  <div class="category-top">
                    <q-avatar :icon="item.icon" :color="item.color" text-color="white" size="42px" />
                    <q-badge color="grey-2" text-color="grey-8">{{ item.code }}</q-badge>
                  </div>
                  <div class="category-title">{{ item.title }}</div>
                  <div class="category-desc">{{ item.description }}</div>
                  <div class="category-result">{{ item.result }}</div>
                </q-card-section>
              </q-card>
            </div>
          </section>

          <!-- Monthly reports -->
          <section class="section-block">
            <div class="section-heading">
              <div>
                <div class="section-kicker">02 / MONTHLY DETAILS</div>
                <h2>每月工作成果</h2>
              </div>
            </div>
            <div class="month-grid">
              <q-card flat bordered class="month-card">
                <q-card-section>
                  <div class="month-header">
                    <div>
                      <div class="section-kicker">NOVEMBER 2026</div>
                      <h3>11 月｜專案建置與技術研究</h3>
                    </div>
                    <q-chip dense color="blue-1" text-color="blue-9">研究・初步設計</q-chip>
                  </div>
                  <div class="month-focus">主要工作：崑山德朋電子 Q20261028005</div>
                  <q-list separator class="work-list">
                    <q-item v-for="(work, i) in november" :key="i">
                      <q-item-section avatar>
                        <q-icon name="check_circle" color="positive" />
                      </q-item-section>
                      <q-item-section>
                        <q-item-label class="work-title">{{ work.title }}</q-item-label>
                        <q-item-label caption>{{ work.detail }}</q-item-label>
                      </q-item-section>
                    </q-item>
                  </q-list>
                  <div class="other-work">
                    <strong>其他工作成果</strong>
                    <ul>
                      <li>G97、G105、G108 共 6 個 STEP 實體轉換及修改。</li>
                      <li>G97-0806 外殼干涉問題修正。</li>
                      <li>裸線治具優化方向及探針形式研究。</li>
                      <li>高頻量測基礎知識與 RF 訓練教材研讀。</li>
                      <li>熟悉 Protel 98、Protel 99 SE、Polar 等工具。</li>
                    </ul>
                  </div>
                </q-card-section>
              </q-card>

              <q-card flat bordered class="month-card">
                <q-card-section>
                  <div class="month-header">
                    <div>
                      <div class="section-kicker">DECEMBER 2026</div>
                      <h3>12 月｜設計完善與品質檢查</h3>
                    </div>
                    <q-chip dense color="green-1" text-color="green-9">修正・驗證準備</q-chip>
                  </div>
                  <div class="month-focus">主要工作：PCIe M.2 PCB 設計</div>
                  <q-list separator class="work-list">
                    <q-item v-for="(work, i) in december" :key="i">
                      <q-item-section avatar>
                        <q-icon name="task_alt" color="positive" />
                      </q-item-section>
                      <q-item-section>
                        <q-item-label class="work-title">{{ work.title }}</q-item-label>
                        <q-item-label caption>{{ work.detail }}</q-item-label>
                      </q-item-section>
                    </q-item>
                  </q-list>
                  <div class="other-work">
                    <strong>其他工作成果</strong>
                    <ul>
                      <li>裸線治具：新增滑塊導軌、鐵氟龍底座及壓線模組。</li>
                      <li>67G 04144 面板：完成初步外觀排版及加工評估。</li>
                      <li>鋁板加工：評估雷射雕刻、陽極處理、蝕刻填墨等製程。</li>
                      <li>8U 面板：確認安裝位置、孔位及印刷定位基準。</li>
                    </ul>
                  </div>
                </q-card-section>
              </q-card>
            </div>
          </section>

          <!-- Category detail -->
          <section class="section-block">
            <div class="section-heading">
              <div>
                <div class="section-kicker">03 / WORK BREAKDOWN</div>
                <h2>工作大項分類分析</h2>
              </div>
            </div>
            <div class="breakdown-grid">
              <q-card v-for="item in breakdown" :key="item.title" flat bordered class="breakdown-card">
                <q-card-section>
                  <div class="breakdown-head">
                    <q-avatar :icon="item.icon" color="blue-grey-1" text-color="blue-grey-9" size="38px" />
                    <div>
                      <h3>{{ item.title }}</h3>
                      <div class="breakdown-result">{{ item.result }}</div>
                    </div>
                  </div>
                  <div class="tag-list">
                    <q-chip v-for="tag in item.tags" :key="tag" dense outline color="blue-grey-7">{{ tag }}</q-chip>
                  </div>
                  <p>{{ item.note }}</p>
                </q-card-section>
              </q-card>
            </div>
          </section>

          <!-- Project tracking -->
          <section class="section-block">
            <div class="section-heading">
              <div>
                <div class="section-kicker">04 / PROJECT TRACKING</div>
                <h2>專案進度與後續追蹤</h2>
              </div>
            </div>
            <q-card flat bordered class="table-card">
              <q-markup-table flat separator="horizontal" class="project-table">
                <thead>
                  <tr>
                    <th class="text-left">專案 / 工作項目</th>
                    <th class="text-left">目前成果</th>
                    <th class="text-left">後續工作</th>
                    <th class="text-left">狀態</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="project in projects" :key="project.name">
                    <td class="project-name">{{ project.name }}</td>
                    <td>{{ project.done }}</td>
                    <td>{{ project.next }}</td>
                    <td><q-badge :color="project.color" :label="project.status" /></td>
                  </tr>
                </tbody>
              </q-markup-table>
            </q-card>
          </section>

          <!-- Summary and next steps -->
          <section class="section-block final-grid">
            <div>
              <div class="section-heading">
                <div>
                  <div class="section-kicker">05 / ACHIEVEMENTS</div>
                  <h2>整體工作成果</h2>
                </div>
              </div>
              <q-card flat bordered class="achievement-card">
                <q-card-section>
                  <q-timeline color="primary" layout="dense">
                    <q-timeline-entry title="PCB 設計與修正" subtitle="PCIe M.2 PCB V1" icon="developer_board">
                      完成初版繪製，針對 PAD 接地、訊號隔離及鋪銅問題進行修正。
                    </q-timeline-entry>
                    <q-timeline-entry title="高頻規格研究" subtitle="PCIe Gen4 / Gen5" icon="query_stats">
                      整理阻抗、插入損耗、回波損耗、串音及差分對內偏斜等測試項目。
                    </q-timeline-entry>
                    <q-timeline-entry title="治具與 3D 結構優化" subtitle="STEP / 裸線治具" icon="precision_manufacturing">
                      完成模型修改及干涉檢查，提出治具結構優化方向。
                    </q-timeline-entry>
                    <q-timeline-entry title="面板加工評估" subtitle="67G 04144 / 8U 面板" icon="grid_view">
                      完成初步排版、孔位定位及加工製程可行性評估。
                    </q-timeline-entry>
                  </q-timeline>
                </q-card-section>
              </q-card>
            </div>
            <div>
              <div class="section-heading">
                <div>
                  <div class="section-kicker">06 / NEXT ACTIONS</div>
                  <h2>下一階段工作重點</h2>
                </div>
              </div>
              <q-card flat bordered class="next-card">
                <q-card-section>
                  <div v-for="(task, i) in nextActions" :key="task" class="next-task">
                    <q-avatar size="28px" color="blue-1" text-color="primary">{{ i + 1 }}</q-avatar>
                    <span>{{ task }}</span>
                  </div>
                  <q-separator class="q-my-md" />
                  <div class="note-box">
                    <q-icon name="info" color="primary" size="20px" />
                    <span>本報告依工作日誌內容歸納；原始紀錄未提供各項實際工時，因此不推算工時占比或工作效率。</span>
                  </div>
                </q-card-section>
              </q-card>
            </div>
          </section>

          <footer class="report-footer">
            <span>工作月報｜2026 年 11–12 月</span>
            <span>資料來源：JOEY 工作日誌_20261217</span>
          </footer>
        </div>

        <q-page-sticky position="bottom-right" :offset="[22, 22]">
          <q-btn round color="primary" icon="print" size="lg" @click="printReport">
            <q-tooltip>列印 / 匯出 PDF</q-tooltip>
          </q-btn>
        </q-page-sticky>
      </q-page>
    </q-page-container>
  </q-layout>
</template>

<script setup>
const categories = [
  {
    id: 1, code: 'A', icon: 'developer_board', color: 'blue-7',
    title: 'PCB 電路設計與 Layout',
    description: 'PCB CAD、各層佈線、GND 鋪銅、PAD / Net 與 Connector 設計。',
    result: '成果｜PCIe M.2 PCB V1 設計及修改'
  },
  {
    id: 2, code: 'B', icon: 'query_stats', color: 'teal-7',
    title: '高頻量測與訊號完整性',
    description: 'PCIe 規格、差動阻抗、Insertion Loss、Return Loss、NEXT。',
    result: '成果｜建立高頻測試規格及阻抗設計概念'
  },
  {
    id: 3, code: 'C', icon: 'precision_manufacturing', color: 'deep-orange-7',
    title: '3D 機構與測試治具',
    description: 'STEP 模型修改、干涉檢查、裸線治具及壓線模組。',
    result: '成果｜3D 模型修改及治具結構優化'
  },
  {
    id: 4, code: 'D', icon: 'rule', color: 'indigo-7',
    title: 'PCB 工具與品質檢查',
    description: 'Protel、Gerber、Gerbv、XOR 比對、DRC 與異常分析。',
    result: '成果｜建立 PCB 圖面檢查及異常分析流程'
  },
  {
    id: 5, code: 'E', icon: 'view_quilt', color: 'brown-7',
    title: '面板設計與加工評估',
    description: '面板排版、孔位定位、鋁板加工及表面處理。',
    result: '成果｜面板外觀及加工製程初步評估'
  }
]

const november = [
  { title: 'Docking Plug PCB 初版繪製', detail: '進行初步 CAD 設計。' },
  { title: 'PCIe Gen4 / M.2 規格研讀', detail: '整理五大量測項目及客戶需求。' },
  { title: 'Polar 差動阻抗試算', detail: '建立 W/S 線寬、線距規劃。' },
  { title: 'PCB Top / Mid Layer 佈線', detail: '推進各層 PCB 設計。' },
  { title: 'GND Netlist、Polygon、KeepOut', detail: '建立接地與鋪銅設計流程。' },
  { title: 'Gerber 圖層辨識及輸出規劃', detail: '建立 PCB 圖層管理概念。' }
]

const december = [
  { title: 'Connector 端及金手指端重繪', detail: '完成 PCB V1 初版繪製。' },
  { title: 'PAD 漏接 GND、Signal Load 隔離', detail: '執行電氣問題修改。' },
  { title: '電阻豬尾巴、金手指與 GND 切齊', detail: '完成圖面修正。' },
  { title: 'Gerber 輸出層檢查', detail: '確認圖層及初步輸出內容。' },
  { title: 'PAD 座標、短路、Polygon 分析', detail: '建立異常檢查方法。' },
  { title: 'Protel 指令、Gerbv、XOR', detail: '熟悉圖面比對流程。' }
]

const breakdown = [
  {
    title: 'PCB 電路設計與 Layout', icon: 'developer_board',
    result: '核心成果：PCIe M.2 PCB V1 設計及修改',
    tags: ['PCB CAD', 'Top / Mid Layer', 'GND Polygon', 'PAD / Net', 'KeepOut', 'Connector'],
    note: '執行 PCB 繪製、佈線、接地鋪銅及連接器相關設計，並針對圖面與電氣問題進行調整。'
  },
  {
    title: '高頻量測與訊號完整性分析', icon: 'query_stats',
    result: '核心成果：建立 PCIe 高頻測試規格及阻抗設計概念',
    tags: ['PCIe Gen4 / Gen5', 'Differential Impedance', 'Insertion Loss', 'Return Loss', 'NEXT', 'Skew', 'Polar'],
    note: '研讀 PCIe 規格與高頻量測項目，理解差動線路、阻抗規劃及測試指標之間的關聯。'
  },
  {
    title: '3D 機構與測試治具設計', icon: 'precision_manufacturing',
    result: '核心成果：完成 3D 模型修改及治具結構優化',
    tags: ['STEP', 'G97', 'G105', 'G108', '干涉檢查', '滑塊導軌', '壓線模組'],
    note: '進行 STEP 模型轉換與修改、外殼干涉修正，並研究裸線治具的導引、固定及壓線結構。'
  },
  {
    title: 'PCB 工具與品質檢查', icon: 'rule',
    result: '核心成果：建立 PCB 圖面檢查及異常分析流程',
    tags: ['Protel 98', 'Protel 99 SE', 'Gerber', 'Gerbv', 'XOR', 'DRC', 'Polygon'],
    note: '使用 PCB 設計及檢視工具進行圖層管理、輸出檢查、版本比對與設計異常分析。'
  },
  {
    title: '面板設計與加工製程評估', icon: 'view_quilt',
    result: '核心成果：完成面板外觀及加工製程初步評估',
    tags: ['67G 04144', '8U 面板', '鋁板', '陽極處理', '雷射雕刻', '蝕刻填墨'],
    note: '進行面板排版、安裝孔位及印刷定位確認，並評估鋁板表面處理與加工方式。'
  }
]

const projects = [
  {
    name: 'PCIe M.2 PCB',
    done: 'V1 繪製及部分問題修正',
    next: 'DRC、阻抗與 Gerber 驗證',
    status: '持續進行', color: 'primary'
  },
  {
    name: '裸線測試治具',
    done: '3D 結構優化方向及模組規劃',
    next: '機構細節與實際裝配確認',
    status: '設計評估', color: 'orange-8'
  },
  {
    name: '67G 04144 面板',
    done: '面板排版及加工方式初步評估',
    next: '加工製程、尺寸與表面處理確認',
    status: '待確認', color: 'grey-7'
  },
  {
    name: 'G97 / G105 / G108',
    done: 'STEP 模型轉換、修改及干涉修正',
    next: '依後續需求確認模型版本',
    status: '階段完成', color: 'positive'
  }
]

const nextActions = [
  '持續完成 PCIe M.2 PCB DRC 檢查與設計修正。',
  '確認 PCB 疊構、線寬線距及差動阻抗，安排高頻特性驗證。',
  '完成 Gerber 各層檢查，確認輸出資料與 PCB 版本一致。',
  '確認裸線治具結構尺寸、材料及實際裝配可行性。',
  '確認 67G 04144 / 8U 面板加工方式、孔位及表面處理規格。'
]

function printReport() {
  window.print()
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'Noto Sans TC', 'Microsoft JhengHei', sans-serif;
  color: #1f2937;
  background: #f3f6fb;
}

* {
  box-sizing: border-box;
}

.report-layout {
  background: #f3f6fb;
}

.report-page {
  min-height: 100vh;
  padding: 30px 22px 54px;
}

.report-shell {
  width: min(1240px, 100%);
  margin: 0 auto;
}

.hero {
  color: #fff;
  padding: 34px 38px 28px;
  border-radius: 22px;
  background: linear-gradient(125deg, #102b50 0%, #174c78 58%, #147d91 100%);
  box-shadow: 0 14px 34px rgba(19, 58, 91, .18);
}

.hero-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 20px;
}

.eyebrow,
.section-kicker {
  font-size: 11px;
  letter-spacing: 1.7px;
  font-weight: 800;
  opacity: .75;
}

.hero h1 {
  font-size: clamp(27px, 4vw, 40px);
  line-height: 1.25;
  margin: 10px 0 7px;
  font-weight: 800;
}

.hero-subtitle {
  margin: 0;
  color: rgba(255, 255, 255, .78);
  font-size: 14px;
}

.period-chip {
  font-weight: 700;
  white-space: nowrap;
}

.hero-bottom {
  display: flex;
  gap: 54px;
  margin-top: 30px;
  padding-top: 20px;
  border-top: 1px solid rgba(255, 255, 255, .2);
}

.hero-meta {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.hero-meta span {
  font-size: 11px;
  color: rgba(255, 255, 255, .68);
}

.hero-meta strong {
  font-size: 14px;
}

.kpi-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
  margin: 20px 0 34px;
}

.kpi-card {
  border-radius: 15px;
  background: #fff;
}

.kpi-label {
  font-size: 12px;
  color: #64748b;
  font-weight: 600;
}

.kpi-value {
  margin-top: 7px;
  font-size: 31px;
  line-height: 1.1;
  font-weight: 800;
  color: #173f68;
}

.kpi-value span {
  font-size: 14px;
  margin-left: 4px;
  color: #64748b;
}

.kpi-note {
  margin-top: 6px;
  font-size: 11px;
  color: #94a3b8;
}

.section-block {
  margin-top: 34px;
}

.section-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 15px;
}

.section-heading h2 {
  font-size: 22px;
  margin: 4px 0 0;
  font-weight: 800;
  color: #172f4b;
}

.section-kicker {
  color: #5d7d9b;
  opacity: 1;
}

.summary-card {
  border-radius: 14px;
  line-height: 1.9;
  color: #475569;
  background: #fff;
}

.category-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 12px;
  margin-top: 14px;
}

.category-card {
  border-radius: 14px;
  background: #fff;
  min-width: 0;
}

.category-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.category-title {
  margin-top: 13px;
  font-size: 14px;
  font-weight: 800;
  color: #203b58;
}

.category-desc {
  min-height: 64px;
  margin-top: 7px;
  font-size: 12px;
  line-height: 1.65;
  color: #64748b;
}

.category-result {
  border-top: 1px solid #e8eef4;
  margin-top: 10px;
  padding-top: 10px;
  font-size: 11px;
  line-height: 1.6;
  font-weight: 700;
  color: #176b78;
}

.month-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.month-card {
  border-radius: 16px;
  background: #fff;
}

.month-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
}

.month-header h3 {
  font-size: 17px;
  margin: 5px 0 0;
  color: #203b58;
  font-weight: 800;
}

.month-focus {
  margin: 16px 0 8px;
  padding: 10px 12px;
  border-radius: 8px;
  background: #f0f6fb;
  color: #285777;
  font-size: 12px;
  font-weight: 700;
}

.work-list .q-item {
  min-height: 54px;
  padding-left: 0;
  padding-right: 0;
}

.work-title {
  font-size: 13px;
  font-weight: 700;
  color: #334155;
}

.q-item__label--caption {
  font-size: 11px;
  line-height: 1.5;
  color: #8492a6;
}

.other-work {
  margin-top: 15px;
  padding: 13px 15px;
  border-radius: 10px;
  background: #f8fafc;
  font-size: 12px;
  color: #526174;
  line-height: 1.8;
}

.other-work strong {
  color: #29445f;
}

.other-work ul {
  margin: 7px 0 0;
  padding-left: 18px;
}

.breakdown-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 13px;
}

.breakdown-card {
  border-radius: 14px;
  background: #fff;
}

.breakdown-head {
  display: flex;
  align-items: center;
  gap: 12px;
}

.breakdown-head h3 {
  margin: 0;
  font-size: 14px;
  font-weight: 800;
  color: #263f59;
}

.breakdown-result {
  margin-top: 4px;
  font-size: 11px;
  color: #168071;
  font-weight: 700;
}

.tag-list {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin: 13px 0 8px;
}

.breakdown-card p {
  margin: 0;
  color: #64748b;
  font-size: 12px;
  line-height: 1.7;
}

.table-card {
  border-radius: 14px;
  overflow: hidden;
  background: #fff;
}

.project-table th {
  background: #f1f5f9;
  color: #50647a;
  font-size: 11px;
  font-weight: 800;
  padding: 13px 15px;
}

.project-table td {
  white-space: normal;
  font-size: 12px;
  line-height: 1.6;
  color: #526174;
  padding: 13px 15px;
}

.project-name {
  font-weight: 800;
  color: #29445f !important;
  min-width: 130px;
}

.final-grid {
  display: grid;
  grid-template-columns: 1.15fr .85fr;
  gap: 18px;
  align-items: stretch;
}

.achievement-card,
.next-card {
  height: calc(100% - 52px);
  border-radius: 14px;
  background: #fff;
}

.achievement-card .q-timeline__title {
  font-size: 13px;
  font-weight: 800;
  color: #29445f;
}

.achievement-card .q-timeline__subtitle {
  font-size: 11px;
  color: #8492a6;
}

.achievement-card .q-timeline__content {
  font-size: 12px;
  line-height: 1.7;
  color: #64748b;
}

.next-task {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  padding: 10px 0;
  color: #475569;
  font-size: 12px;
  line-height: 1.7;
}

.next-task span {
  padding-top: 3px;
}

.note-box {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  color: #718096;
  font-size: 11px;
  line-height: 1.7;
}

.report-footer {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  margin-top: 35px;
  padding-top: 15px;
  border-top: 1px solid #dce4ed;
  color: #94a3b8;
  font-size: 11px;
}

@media (max-width: 900px) {
  .category-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .category-desc {
    min-height: auto;
  }

  .month-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
  .report-page {
    padding: 14px 10px 36px;
  }

  .hero {
    padding: 25px 21px;
    border-radius: 16px;
  }

  .hero-top {
    flex-direction: column;
  }

  .hero-bottom {
    flex-direction: column;
    gap: 14px;
    margin-top: 20px;
  }

  .kpi-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 9px;
  }

  .kpi-card .q-card__section {
    padding: 13px;
  }

  .kpi-value {
    font-size: 27px;
  }

  .category-grid,
  .breakdown-grid,
  .final-grid {
    grid-template-columns: 1fr;
  }

  .section-heading h2 {
    font-size: 19px;
  }

  .month-header {
    flex-direction: column;
  }

  .project-table {
    min-width: 680px;
  }

  .table-card {
    overflow-x: auto;
  }

  .report-footer {
    flex-direction: column;
  }
}

@media print {
  @page {
    size: A4;
    margin: 12mm;
  }

  body,
  .report-layout,
  .report-page {
    background: #fff !important;
  }

  .report-page {
    padding: 0;
  }

  .report-shell {
    width: 100%;
  }

  .hero {
    print-color-adjust: exact;
    -webkit-print-color-adjust: exact;
    box-shadow: none;
  }

  .q-page-sticky {
    display: none !important;
  }

  .section-block,
  .month-card,
  .breakdown-card,
  .achievement-card,
  .next-card {
    break-inside: avoid;
  }

  .kpi-grid {
    grid-template-columns: repeat(4, 1fr);
  }

  .category-grid {
    grid-template-columns: repeat(5, 1fr);
  }

  .month-grid,
  .breakdown-grid,
  .final-grid {
    grid-template-columns: 1fr 1fr;
  }

  .q-card {
    box-shadow: none !important;
  }
}
</style>
