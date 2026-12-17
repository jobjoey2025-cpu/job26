<template>
  <q-page class="pcb-page">
    <div class="page-shell">
      <header class="hero">
        <div class="hero-content">
          <div class="eyebrow">ENGINEERING WORKFLOW · PROTEL 99 SE</div>
          <h1>PCB 檢圖與異常分析 SOP</h1>
          <p>整合 Protel DRC、Gerber XOR、GPT、OpenCV 與 Macro，建立可重複執行的 PCB 檢查流程。</p>
          <div class="hero-tags">
            <q-chip dense color="white" text-color="primary" icon="fact_check">檢查標準化</q-chip>
            <q-chip dense color="white" text-color="primary" icon="schema">資料結構化</q-chip>
            <q-chip dense color="white" text-color="primary" icon="autorenew">流程自動化</q-chip>
          </div>
        </div>
        <div class="hero-mark">
          <q-icon name="developer_board" />
        </div>
      </header>
      <div class="q-pa-md q-gutter-sm">
        <q-btn color="white" text-color="black" label="BLG" href="https://joey2026.blogspot.com/2026/12/pcb-quasar.html" target="_blank" />
        <!-- <q-btn color="white" text-color="black" label="Standard" /> -->

        <q-btn color="primary" label="Primary" />
        <q-btn color="secondary" label="Secondary" />
        <q-btn color="amber" glossy label="Amber" />
        <q-btn color="brown-5" label="Brown 5" />
        <q-btn color="deep-orange" glossy label="Deep Orange" />
        <q-btn color="purple" label="Purple" />
        <q-btn color="black" label="Black" />
      </div>
      <q-card flat bordered class="overview-card">
        <q-card-section class="row items-center q-col-gutter-md">
          <div class="col-12 col-md">
            <div class="section-kicker">INSPECTION OVERVIEW</div>
            <div class="text-h5 text-weight-bold">六大 PCB 檢查目標</div>
            <div class="text-grey-7 q-mt-xs">由電氣連接、幾何規則到阻抗與焊盤位置，逐項確認設計品質。</div>
          </div>
          <div class="col-12 col-md-auto">
            <q-badge color="primary" class="q-pa-sm">核心：DRC + PAD 座標分析</q-badge>
          </div>
        </q-card-section>
        <q-separator />
        <q-card-section>
          <div class="row q-col-gutter-sm">
            <div v-for="item in targets" :key="item.no" class="col-12 col-sm-6 col-lg-4">
              <div class="target-item">
                <q-avatar :color="item.color" text-color="white" size="38px">
                  <q-icon :name="item.icon" />
                </q-avatar>
                <div>
                  <div class="text-weight-bold">{{ item.title }}</div>
                  <div class="text-caption text-grey-7">{{ item.detail }}</div>
                </div>
              </div>
            </div>
          </div>
        </q-card-section>
      </q-card>

      <section class="section-block">
        <div class="section-heading">
          <div>
            <div class="section-kicker">01 · TOOLCHAIN</div>
            <h2>檢查工具與分工</h2>
          </div>
          <q-badge outline color="primary">依任務選擇工具</q-badge>
        </div>
        <div class="row q-col-gutter-md">
          <div v-for="tool in tools" :key="tool.name" class="col-12 col-sm-6 col-lg-3">
            <q-card flat bordered class="tool-card">
              <q-card-section>
                <q-avatar rounded size="46px" :color="tool.color" :text-color="tool.textColor">
                  <q-icon :name="tool.icon" size="25px" />
                </q-avatar>
                <div class="text-h6 text-weight-bold q-mt-md">{{ tool.name }}</div>
                <q-badge class="q-mt-xs" :color="tool.badgeColor">{{ tool.role }}</q-badge>
                <ul class="compact-list">
                  <li v-for="task in tool.tasks" :key="task">{{ task }}</li>
                </ul>
              </q-card-section>
            </q-card>
          </div>
        </div>
      </section>

      <section class="section-block">
        <div class="section-heading">
          <div>
            <div class="section-kicker">02 · PROTEL 99 SE</div>
            <h2>Protel 實際檢查 SOP</h2>
          </div>
        </div>
        <div class="row q-col-gutter-md">
          <div class="col-12 col-lg-6">
            <q-card flat bordered class="full-height">
              <q-card-section>
                <div class="row items-center q-gutter-sm">
                  <q-icon name="layers" color="primary" size="26px" />
                  <div class="text-h6 text-weight-bold">Polygon 鋪銅檢查</div>
                </div>
                <q-list separator class="q-mt-sm">
                  <q-item v-for="row in polygonSteps" :key="row.title">
                    <q-item-section avatar><q-icon :name="row.icon" color="primary" /></q-item-section>
                    <q-item-section>
                      <q-item-label class="text-weight-medium">{{ row.title }}</q-item-label>
                      <q-item-label caption>{{ row.detail }}</q-item-label>
                    </q-item-section>
                  </q-item>
                </q-list>
                <q-banner rounded class="bg-orange-1 text-orange-10 q-mt-md">
                  <template v-slot:avatar><q-icon name="warning" /></template>
                  修改 Polygon 後應重新計算鋪銅，並確認 GND 連續性及實際 Net 連接；不能只依畫面外觀判斷。
                </q-banner>
              </q-card-section>
            </q-card>
          </div>
          <div class="col-12 col-lg-6">
            <q-card flat bordered class="full-height">
              <q-card-section>
                <div class="row items-center q-gutter-sm">
                  <q-icon name="description" color="primary" size="26px" />
                  <div class="text-h6 text-weight-bold">產生 PCB 文字報告</div>
                </div>
                <q-timeline color="primary" layout="dense" class="q-mt-md">
                  <q-timeline-entry title="Spread / Export" subtitle="步驟 1">
                    匯出需要的物件資料，避免直接選取 All；注意 Spreadsheet 可能不包含完整 Net 資訊。
                  </q-timeline-entry>
                  <q-timeline-entry title="Design → Rules → Run DRC" subtitle="步驟 2">
                    執行 DRC。需要即時檢查時開啟 Online DRC；平時可依操作需求關閉以維持速度。
                  </q-timeline-entry>
                  <q-timeline-entry title="Report → Board Information" subtitle="步驟 3">
                    產生 PCB 板級統計資訊。
                  </q-timeline-entry>
                  <q-timeline-entry title="Export / 整理資料" subtitle="步驟 4">
                    整理文字報告及座標資料，供後續 GPT 分析。
                  </q-timeline-entry>
                </q-timeline>
              </q-card-section>
            </q-card>
          </div>
        </div>

        <q-card flat bordered class="q-mt-md">
          <q-card-section>
            <div class="text-h6 text-weight-bold">ERC 與 DRC 的差異</div>
            <div class="text-caption text-grey-7 q-mb-md">PCB 檢圖應以 DRC 為主要依據，ERC 用於原理圖電氣規則檢查。</div>
            <q-markup-table flat bordered wrap-cells>
              <thead>
                <tr>
                  <th class="text-left">比較項目</th>
                  <th class="text-left">ERC</th>
                  <th class="text-left">DRC</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="row in ercDrc" :key="row.item">
                  <td class="text-weight-medium">{{ row.item }}</td>
                  <td>{{ row.erc }}</td>
                  <td>{{ row.drc }}</td>
                </tr>
              </tbody>
            </q-markup-table>
          </q-card-section>
        </q-card>
      </section>

      <section class="section-block">
        <div class="section-heading">
          <div>
            <div class="section-kicker">03 · AI DATA ANALYSIS</div>
            <h2>GPT / AI 輔助分析</h2>
          </div>
        </div>
        <q-card flat bordered>
          <q-card-section>
            <div class="text-subtitle1 text-weight-bold q-mb-sm">可提供 GPT 的資料</div>
            <q-markup-table flat separator="horizontal" wrap-cells>
              <thead>
                <tr>
                  <th class="text-left">輸入資料</th>
                  <th class="text-left">分析能力</th>
                  <th class="text-left">優先程度</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="row in aiInputs" :key="row.file">
                  <td class="text-weight-medium">{{ row.file }}</td>
                  <td>{{ row.analysis }}</td>
                  <td><q-badge
                      :color="row.priority === '最高' ? 'positive' : row.priority === '高' ? 'primary' : 'grey'">{{
                        row.priority }}</q-badge></td>
                </tr>
              </tbody>
            </q-markup-table>
            <q-banner rounded class="bg-blue-1 text-blue-10 q-mt-md">
              <template v-slot:avatar><q-icon name="tips_and_updates" /></template>
              建議優先提供 ASCII.PCB、Gerber 與 DRC Report。文字及座標資料通常比單純圖片更適合精確分析。
            </q-banner>
          </q-card-section>
        </q-card>

        <div class="row q-col-gutter-md q-mt-sm">
          <div class="col-12 col-lg-6">
            <q-card flat bordered class="full-height">
              <q-card-section>
                <div class="text-h6 text-weight-bold">PAD 座標異常案例</div>
                <div class="text-caption text-grey-7">既有比對資料摘要，數值仍須回到原始檔案驗證。</div>
                <div class="metric-grid q-mt-md">
                  <div v-for="metric in padMetrics" :key="metric.label" class="metric">
                    <div class="metric-value">{{ metric.value }}</div>
                    <div class="metric-label">{{ metric.label }}</div>
                  </div>
                </div>
                <q-separator class="q-my-md" />
                <div class="text-subtitle2 text-weight-bold">工程判讀</div>
                <ul class="compact-list">
                  <li>941 個 PAD 曾呈現一致方向的 Y 軸偏移，約 0.0879 mm；X 軸未見明顯偏移。</li>
                  <li>整體一致偏移需先排除原點、單位、版本及資料轉換差異。</li>
                  <li>Track 數量與銅箔面積不同，應搭配圖層及 Net 資料確認。</li>
                </ul>
              </q-card-section>
            </q-card>
          </div>
          <div class="col-12 col-lg-6">
            <q-card flat bordered class="full-height">
              <q-card-section>
                <div class="text-h6 text-weight-bold">PAD 錯位篩選標準</div>
                <q-list separator>
                  <q-item v-for="(step, idx) in padChecks" :key="step">
                    <q-item-section avatar><q-avatar color="blue-1" text-color="primary" size="28px">{{ idx + 1
                    }}</q-avatar></q-item-section>
                    <q-item-section>{{ step }}</q-item-section>
                  </q-item>
                </q-list>
                <q-banner rounded class="bg-orange-1 text-orange-10 q-mt-md">
                  <template v-slot:avatar><q-icon name="priority_high" /></template>
                  建議初篩公差 ±1 mil。優先複查區域：X 約 1961～2034 mil、Y 約 2304～2354 mil。
                </q-banner>
              </q-card-section>
            </q-card>
          </div>
        </div>

        <q-card flat bordered class="q-mt-md">
          <q-card-section>
            <div class="text-h6 text-weight-bold">PAD 重疊幾何案例</div>
            <div class="text-caption text-grey-7 q-mb-md">以 PAD 直徑 29.528 mil 計算。</div>
            <div class="row q-col-gutter-md">
              <div v-for="sample in overlapSamples" :key="sample.distance" class="col-12 col-sm-6">
                <div class="overlap-box">
                  <div class="text-caption text-grey-7">中心距離 {{ sample.distance }} mil</div>
                  <div class="text-h4 text-weight-bold text-negative">{{ sample.overlap }} mil</div>
                  <div class="text-caption">估算幾何重疊量</div>
                </div>
              </div>
            </div>
            <q-banner dense rounded class="bg-grey-2 q-mt-md text-grey-9">
              幾何重疊不一定代表電氣短路；仍須確認 PAD 的 Net、圖層與實際銅箔形狀。
            </q-banner>
          </q-card-section>
        </q-card>
      </section>

      <section class="section-block">
        <div class="section-heading">
          <div>
            <div class="section-kicker">04 · GERBER / IMAGE</div>
            <h2>Gerber、XOR 與 OpenCV 檢查</h2>
          </div>
        </div>
        <div class="row q-col-gutter-md">
          <div class="col-12 col-lg-6">
            <q-card flat bordered class="full-height">
              <q-card-section>
                <div class="row items-center q-gutter-sm"><q-icon name="layers" color="primary" size="25px" />
                  <div class="text-h6 text-weight-bold">Gerber / Gerbv</div>
                </div>
                <q-list separator>
                  <q-item v-for="item in gerberTasks" :key="item.title">
                    <q-item-section>
                      <q-item-label class="text-weight-medium">{{ item.title }}</q-item-label>
                      <q-item-label caption>{{ item.detail }}</q-item-label>
                    </q-item-section>
                  </q-item>
                </q-list>
                <q-banner rounded class="bg-orange-1 text-orange-10 q-mt-md">
                  XOR 差異不等於實際短路。比對前需確認單位、原點及影像比例一致。
                </q-banner>
              </q-card-section>
            </q-card>
          </div>
          <div class="col-12 col-lg-6">
            <q-card flat bordered class="full-height">
              <q-card-section>
                <div class="row items-center q-gutter-sm"><q-icon name="center_focus_strong" color="primary"
                    size="25px" />
                  <div class="text-h6 text-weight-bold">OpenCV / Google Colab</div>
                </div>
                <q-markup-table flat dense>
                  <thead>
                    <tr>
                      <th class="text-left">功能</th>
                      <th class="text-left">分析方式</th>
                      <th class="text-left">輸出</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="row in cvTasks" :key="row.name">
                      <td>{{ row.name }}</td>
                      <td>{{ row.method }}</td>
                      <td>{{ row.output }}</td>
                    </tr>
                  </tbody>
                </q-markup-table>
                <q-banner rounded class="bg-blue-1 text-blue-10 q-mt-md">
                  影像量測受解析度、縮放、抗鋸齒及校正影響；正式線寬與 Clearance 仍以 PCB DRC 或 Gerber 幾何資料為準。
                </q-banner>
              </q-card-section>
            </q-card>
          </div>
        </div>
      </section>

      <section class="section-block">
        <div class="section-heading">
          <div>
            <div class="section-kicker">05 · MACRO AUTOMATION</div>
            <h2>Protel Macro 自動化開發</h2>
          </div>
          <q-badge color="positive">建議優先開發</q-badge>
        </div>
        <q-card flat bordered>
          <q-card-section>
            <div class="flow">
              <div v-for="(node, idx) in macroFlow" :key="node.title" class="flow-part">
                <div class="flow-node">
                  <q-icon :name="node.icon" size="25px" color="primary" />
                  <div class="text-weight-bold">{{ node.title }}</div>
                  <div class="text-caption text-grey-7">{{ node.detail }}</div>
                </div>
                <q-icon v-if="idx < macroFlow.length - 1" class="flow-arrow" name="south" color="grey-5" size="22px" />
              </div>
            </div>
            <q-separator class="q-my-lg" />
            <div class="text-subtitle1 text-weight-bold q-mb-sm">Macro 功能規劃</div>
            <q-markup-table flat bordered wrap-cells>
              <thead>
                <tr>
                  <th class="text-left">功能</th>
                  <th class="text-left">說明</th>
                  <th class="text-left">優先程度</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="row in macroFeatures" :key="row.name">
                  <td class="text-weight-medium">{{ row.name }}</td>
                  <td>{{ row.detail }}</td>
                  <td><q-badge
                      :color="row.priority === '最高' ? 'positive' : row.priority === '高' ? 'primary' : 'grey'">{{
                        row.priority }}</q-badge></td>
                </tr>
              </tbody>
            </q-markup-table>
            <q-banner rounded class="bg-grey-2 q-mt-md">
              <template v-slot:avatar><q-icon name="info" color="primary" /></template>
              Protel 99 SE Macro 使用 .BAS。若編輯器無法直接儲存，請使用 Export 匯出；實際可讀取的物件與欄位需依該版本 Macro API 驗證。
            </q-banner>
          </q-card-section>
        </q-card>
      </section>

      <section class="section-block">
        <div class="section-heading">
          <div>
            <div class="section-kicker">06 · CAPABILITY MATRIX</div>
            <h2>檢查項目與工具對照</h2>
          </div>
        </div>
        <q-card flat bordered>
          <q-card-section>
            <div class="text-caption text-grey-7 q-mb-sm">◎ 主要適用　○ 輔助分析　△ 需額外資料或程式支援　— 不適用或不建議作為主要工具</div>
            <q-markup-table flat bordered dense wrap-cells>
              <thead>
                <tr>
                  <th class="text-left">檢查項目</th>
                  <th v-for="tool in matrixTools" :key="tool">{{ tool }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="row in capabilityMatrix" :key="row.name">
                  <td class="text-weight-medium">{{ row.name }}</td>
                  <td v-for="(value, idx) in row.values" :key="idx" class="text-center"><span
                      :class="matrixClass(value)">{{
                        value }}</span></td>
                </tr>
              </tbody>
            </q-markup-table>
          </q-card-section>
        </q-card>
      </section>

      <section class="section-block">
        <div class="section-heading">
          <div>
            <div class="section-kicker">07 · STANDARD WORKFLOW</div>
            <h2>正式 PCB 檢查作業流程</h2>
          </div>
        </div>
        <q-card flat bordered>
          <q-card-section>
            <q-stepper v-model="activeStep" vertical color="primary" animated>
              <q-step v-for="step in workflow" :key="step.name" :name="step.name" :title="step.title"
                :caption="step.caption" :icon="step.icon" :done="activeStep > step.name">
                {{ step.detail }}
                <div class="q-mt-md row q-gutter-sm">
                  <q-btn v-if="activeStep > 1" flat color="primary" label="上一步" @click="activeStep--" />
                  <q-btn v-if="activeStep < workflow.length" color="primary" label="下一步" @click="activeStep++" />
                  <q-btn v-else color="positive" label="完成流程" icon="check" @click="activeStep = 1" />
                </div>
              </q-step>
            </q-stepper>
          </q-card-section>
        </q-card>
      </section>

      <section class="section-block">
        <div class="section-heading">
          <div>
            <div class="section-kicker">08 · ROADMAP</div>
            <h2>後續開發建議</h2>
          </div>
        </div>
        <div class="row q-col-gutter-md">
          <div v-for="phase in roadmap" :key="phase.phase" class="col-12 col-md-4">
            <q-card flat bordered class="roadmap-card">
              <q-card-section>
                <q-badge color="primary">{{ phase.phase }}</q-badge>
                <div class="text-h6 text-weight-bold q-mt-sm">{{ phase.title }}</div>
                <div class="text-body2 text-grey-7">{{ phase.task }}</div>
                <q-separator class="q-my-md" />
                <div class="text-caption text-grey-6">預期成果</div>
                <div class="text-weight-medium">{{ phase.result }}</div>
              </q-card-section>
            </q-card>
          </div>
        </div>
      </section>

      <q-card flat class="conclusion-card">
        <q-card-section>
          <div class="section-kicker text-white">FINAL OBJECTIVE</div>
          <div class="text-h4 text-weight-bold q-mt-sm">建立可重複執行的 PCB 自動化檢查流程</div>
          <p class="q-mt-md conclusion-text">Protel 99 SE 負責正式 DRC，Macro 負責結構化資料匯出，GPT 負責座標與異常分析，Gerbv 負責圖層 XOR，OpenCV
            負責影像與幾何輔助驗證。</p>
          <div class="pipeline-line">
            <q-chip v-for="(name, idx) in finalPipeline" :key="name" color="white" text-color="primary"
              icon="chevron_right">{{ name }}</q-chip>
          </div>
        </q-card-section>
      </q-card>

      <footer class="page-footer">
        PCB Inspection & Analysis SOP <span>·</span> Protel 99 SE Workflow
      </footer>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const activeStep = ref(1)

const targets = [
  { no: 1, title: 'PAD 檢查', detail: '重複座標、重疊、排列偏移', icon: 'radio_button_checked', color: 'primary' },
  { no: 2, title: '線寬檢查', detail: 'Track Width 是否符合規範', icon: 'straighten', color: 'indigo' },
  { no: 3, title: '線距檢查', detail: '銅箔、線路與 PAD 間距', icon: 'space_bar', color: 'teal' },
  { no: 4, title: '短路檢查', detail: 'Copper Short 與實際銅箔連接', icon: 'bolt', color: 'negative' },
  { no: 5, title: '網路檢查', detail: 'Unrouted Net 與未完成連線', icon: 'device_hub', color: 'orange' },
  { no: 6, title: '阻抗檢查', detail: 'Impedance 是否符合設計要求', icon: 'show_chart', color: 'deep-purple' }
]

const tools = [
  { name: 'Protel 99 SE / 98', role: '主要檢查工具', badgeColor: 'positive', icon: 'developer_board', color: 'blue-1', textColor: 'primary', tasks: ['DRC 規則檢查', 'Polygon Rebuild', 'Net / PAD / Track 資料'] },
  { name: 'Gerber / Gerbv', role: '圖層比對', badgeColor: 'blue', icon: 'layers', color: 'teal-1', textColor: 'teal-9', tasks: ['GTL 銅箔檢查', 'XOR 圖層比對', '人工視覺檢查'] },
  { name: 'OpenCV / Colab', role: '影像與幾何分析', badgeColor: 'blue', icon: 'center_focus_strong', color: 'purple-1', textColor: 'deep-purple', tasks: ['PAD 排列對齊', '影像差異分析', '線寬與間距輔助量測'] },
  { name: 'GPT / Gemini / Macro', role: '資料分析與自動化', badgeColor: 'positive', icon: 'psychology', color: 'orange-1', textColor: 'deep-orange', tasks: ['ASCII / BAS 文字分析', 'PAD 座標比對', 'CSV 異常報告'] }
]

const polygonSteps = [
  { title: 'Rebuild Polygon', detail: '必要時透過 Move Polygon Vertices 觸發重新計算鋪銅。', icon: 'refresh' },
  { title: '分圖層檢查', detail: '逐一檢查各銅箔層的鋪銅結果。', icon: 'layers' },
  { title: 'GND 連續性', detail: '確認 GND 銅箔是否連續，避免孤島或中斷。', icon: 'cable' },
  { title: 'MultiLayer PAD', detail: '確認 PAD 的跨層屬性及層間連接。', icon: 'hub' },
  { title: 'Net 驗證', detail: '搭配 DRC 與 Net 資訊確認電氣連接，不只看畫面。', icon: 'rule' }
]

const ercDrc = [
  { item: '全名', erc: 'Electrical Rules Check', drc: 'Design Rules Check' },
  { item: '執行環境', erc: 'Advanced Schematic', drc: 'Advanced PCB' },
  { item: '檢查對象', erc: '原理圖', drc: 'PCB 圖面' },
  { item: '短路 / 連接', erc: '電氣連接邏輯', drc: 'PCB 銅箔幾何及電氣規則' },
  { item: '未連接', erc: '懸空腳位、網路標籤', drc: 'Unrouted Net' },
  { item: '線寬 / 間距', erc: '不檢查 PCB 線寬與間距', drc: '檢查 Width 與 Clearance' }
]

const aiInputs = [
  { file: 'ASCII.PCB', analysis: 'PAD 座標、尺寸、Net、Track', priority: '最高' },
  { file: 'Gerber (.GTL)', analysis: '銅箔位置、圖層差異、XOR', priority: '高' },
  { file: 'PCB DRC Report', analysis: '短路、間距、線寬違規', priority: '高' },
  { file: 'Board Information', analysis: 'PCB 板級統計資料', priority: '中' },
  { file: 'Spreadsheet', analysis: '元件及物件資訊；Net 欄位可能不完整', priority: '中' },
  { file: 'JPG / PNG', analysis: '外觀、排列與影像差異', priority: '中' }
]

const padMetrics = [
  { value: '1,005', label: 'PAD 數量' },
  { value: '899', label: 'MultiLayer PAD' },
  { value: '941', label: '曾觀察到 Y 軸偏移的 PAD' },
  { value: '0.0879 mm', label: '案例中的 Y 軸偏移量' }
]

const padChecks = [
  '取得兩份 PCB 的 PAD X、Y 座標。',
  '比對座標並計算 X / Y 偏移量。',
  '依偏移程度排序，列出最可疑的前 10 個 PAD。',
  '輸出 PAD 編號、XY 座標及偏移量 CSV。',
  '回到原始 PCB 與機構尺寸進行最終確認。'
]

const overlapSamples = [
  { distance: '3.937', overlap: '25.591' },
  { distance: '6.890', overlap: '22.638' }
]

const gerberTasks = [
  { title: '人工檢查', detail: '以 Gerbv 觀察 PAD、Track 及銅箔外觀。' },
  { title: 'XOR 比對', detail: '比較兩版 GTL，找出圖形差異區域。' },
  { title: '差異分類', detail: '分別確認 PAD、Track 與銅箔變化。' },
  { title: '座標輸出', detail: '將可疑差異位置整理成清單或 CSV。' }
]

const cvTasks = [
  { name: 'PAD 中心定位', method: '圓形 / 輪廓偵測', output: 'XY 座標' },
  { name: 'PAD 排列', method: '間距與直線擬合', output: '排列偏差' },
  { name: 'PAD 對齊', method: 'X / Y 軸比較', output: '偏移量' },
  { name: '線寬量測', method: '影像輪廓分析', output: '線寬數值' },
  { name: '線距量測', method: '幾何距離分析', output: '間距數值' },
  { name: 'XOR 差異', method: 'Image Difference', output: '差異區域' }
]

const macroFlow = [
  { title: 'Protel 99 SE PCB', detail: '原始設計資料', icon: 'developer_board' },
  { title: 'Protel Macro (.BAS)', detail: '讀取 PAD / Net / Track / 座標', icon: 'terminal' },
  { title: 'TXT / CSV Export', detail: '整理結構化文字資料', icon: 'table_view' },
  { title: 'GPT / Gemini', detail: '分析、比對、找出異常', icon: 'psychology' },
  { title: '異常分析報告', detail: '座標、偏移、重疊與 CSV', icon: 'summarize' }
]

const macroFeatures = [
  { name: 'PAD Statistics', detail: 'PAD 數量及尺寸統計', priority: '高' },
  { name: 'PAD Coordinate', detail: '匯出 PAD XY 座標', priority: '最高' },
  { name: 'PAD Net Statistics', detail: 'PAD 與 Net 對應統計', priority: '最高' },
  { name: 'Duplicate PAD', detail: '重複座標檢查', priority: '高' },
  { name: 'Track Statistics', detail: '線路數量及線寬統計', priority: '中' },
  { name: 'Layer Statistics', detail: '各圖層物件統計', priority: '中' },
  { name: 'CSV Export', detail: '匯出分析資料', priority: '最高' }
]

const matrixTools = ['Protel DRC', 'GPT', 'Gerbv', 'OpenCV', 'Macro']
const capabilityMatrix = [
  { name: 'PAD 重複', values: ['△', '◎', '△', '○', '◎'] },
  { name: 'PAD 偏移', values: ['△', '◎', '○', '◎', '◎'] },
  { name: 'PAD 重疊', values: ['○', '◎', '○', '○', '◎'] },
  { name: '線寬', values: ['◎', '○', '○', '○', '△'] },
  { name: 'Clearance', values: ['◎', '○', '○', '○', '△'] },
  { name: '銅箔短路', values: ['◎', '○', '○', '△', '△'] },
  { name: 'Unrouted Net', values: ['◎', '○', '—', '—', '○'] },
  { name: '阻抗', values: ['△', '○', '—', '—', '—'] },
  { name: 'XOR 比對', values: ['—', '◎', '◎', '◎', '—'] }
]

const workflow = [
  { name: 1, title: '取得原始 PCB 資料', caption: 'PCB / ASCII / Gerber / DRC Report', icon: 'folder_open', detail: '收集原始 PCB、ASCII PCB、Gerber 圖層及既有 DRC 報告，並確認版本、單位與座標原點。' },
  { name: 2, title: 'Protel 99 SE 執行 DRC', caption: 'Short / Clearance / Width / Unrouted Net', icon: 'rule', detail: '執行 PCB 設計規則檢查，整理違規類型、位置及相關 Net。' },
  { name: 3, title: 'Polygon Rebuild', caption: '各層鋪銅與 GND 連續性', icon: 'layers', detail: '重新計算必要的 Polygon，確認各層鋪銅、GND 連續性與連接狀態。' },
  { name: 4, title: '匯出結構化文字資料', caption: 'Board Information / PAD / Net / Track', icon: 'data_object', detail: '匯出板級統計、PAD 座標、Net 與 Track 資料，盡量保留可追溯的物件識別資訊。' },
  { name: 5, title: 'GPT 座標分析', caption: '重複 / 偏移 / 重疊 / 對稱性', icon: 'psychology', detail: '比較座標、計算偏移量並排序可疑 PAD，產生可供工程師複查的異常清單。' },
  { name: 6, title: 'Gerbv XOR 比對', caption: '兩版 Gerber 圖層差異', icon: 'compare', detail: '確認圖層對位後執行 XOR，分類 PAD、Track 及銅箔差異。' },
  { name: 7, title: 'OpenCV 輔助驗證', caption: '影像對齊 / 線寬 / 線距', icon: 'center_focus_strong', detail: '以影像分析輔助確認排列與幾何特徵；正式規則仍以 DRC 或 Gerber 幾何資料為準。' },
  { name: 8, title: '產生異常報告', caption: 'CSV / 座標 / 偏移量 / 異常類型', icon: 'summarize', detail: '輸出 PAD 編號、座標、偏移量、異常類型及檢查依據。' },
  { name: 9, title: '人工確認及修正', caption: '回到 Protel 修正並重跑 DRC', icon: 'task_alt', detail: '由工程師確認異常是否成立，完成修正後重新執行 DRC 並留存版本紀錄。' }
]

const roadmap = [
  { phase: 'PHASE 01', title: 'Protel Macro 資料匯出', task: '開發 PAD / Net / Track 結構化資料輸出。', result: '建立穩定的 TXT / CSV 資料來源' },
  { phase: 'PHASE 02', title: 'GPT 座標分析', task: '自動比對 PAD 座標、重疊與排列偏差。', result: '產生 PAD 異常座標報告' },
  { phase: 'PHASE 03', title: 'Gerber + OpenCV', task: '整合圖層 XOR、影像定位與幾何輔助檢查。', result: '建立圖像與資料交叉驗證流程' }
]

const finalPipeline = ['Protel 99 SE', 'Macro', 'CSV', 'GPT', '異常分析報告']

function matrixClass(value) {
  return {
    'matrix-main': value === '◎',
    'matrix-assist': value === '○',
    'matrix-caution': value === '△',
    'matrix-none': value === '—'
  }
}
</script>

<style scoped>
.pcb-page {
  background: #f4f7fb;
  color: #1f2937;
  min-height: 100vh;
}

.page-shell {
  max-width: 1440px;
  margin: 0 auto;
  padding: 28px clamp(16px, 3vw, 42px) 36px;
}

.hero {
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 250px;
  padding: clamp(28px, 5vw, 58px);
  border-radius: 22px;
  color: white;
  background: linear-gradient(120deg, #12345b 0%, #176b87 58%, #279b9a 100%);
  box-shadow: 0 16px 38px rgba(21, 65, 94, .18);
}

.hero::after {
  content: '';
  position: absolute;
  width: 440px;
  height: 440px;
  border: 1px solid rgba(255, 255, 255, .13);
  border-radius: 50%;
  right: -110px;
  top: -210px;
  box-shadow: 0 0 0 34px rgba(255, 255, 255, .035), 0 0 0 72px rgba(255, 255, 255, .025);
}

.hero-content {
  position: relative;
  z-index: 1;
  max-width: 820px;
}

.eyebrow,
.section-kicker {
  font-size: 11px;
  letter-spacing: .16em;
  font-weight: 800;
  opacity: .78;
}

.hero h1 {
  margin: 12px 0 10px;
  font-size: clamp(30px, 4vw, 48px);
  line-height: 1.16;
  font-weight: 850;
  letter-spacing: -.035em;
}

.hero p {
  max-width: 720px;
  margin: 0;
  color: rgba(255, 255, 255, .84);
  font-size: 16px;
  line-height: 1.8;
}

.hero-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: 22px;
}

.hero-mark {
  position: relative;
  z-index: 1;
  padding: 20px;
  color: rgba(255, 255, 255, .18);
}

.hero-mark .q-icon {
  font-size: clamp(90px, 13vw, 170px);
}

.overview-card {
  margin-top: 22px;
  border-radius: 18px;
}

.section-block {
  margin-top: 42px;
}

.section-heading {
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 18px;
}

.section-heading h2 {
  margin: 5px 0 0;
  font-size: clamp(23px, 2.4vw, 30px);
  font-weight: 800;
  letter-spacing: -.025em;
}

.section-kicker {
  color: #16818b;
}

.target-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  height: 100%;
  border: 1px solid #e7edf4;
  border-radius: 13px;
  background: #fbfdff;
}

.tool-card {
  height: 100%;
  border-radius: 16px;
  transition: transform .2s, box-shadow .2s;
}

.tool-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 24px rgba(31, 55, 80, .08);
}

.compact-list {
  margin: 12px 0 0;
  padding-left: 19px;
  color: #596579;
  font-size: 13px;
  line-height: 1.9;
}

.full-height {
  height: 100%;
  border-radius: 16px;
}

.metric-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px;
}

.metric {
  padding: 15px;
  border-radius: 12px;
  background: #f1f6fb;
}

.metric-value {
  font-size: clamp(20px, 2.4vw, 27px);
  font-weight: 850;
  color: #176b87;
}

.metric-label {
  margin-top: 4px;
  color: #64748b;
  font-size: 12px;
}

.overlap-box {
  padding: 18px;
  border-radius: 13px;
  background: #fff5f4;
  border: 1px solid #ffe0dc;
}

.flow {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  gap: 5px;
}

.flow-part {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.flow-node {
  width: min(100%, 520px);
  padding: 16px;
  text-align: center;
  border: 1px solid #dce8f1;
  border-radius: 13px;
  background: #f8fbfe;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
}

.flow-arrow {
  margin: 5px 0;
}

.matrix-main {
  color: #087f5b;
  font-weight: 900;
  font-size: 18px;
}

.matrix-assist {
  color: #2563eb;
  font-weight: 800;
  font-size: 18px;
}

.matrix-caution {
  color: #d97706;
  font-weight: 800;
  font-size: 18px;
}

.matrix-none {
  color: #a0a8b4;
}

.roadmap-card {
  height: 100%;
  border-radius: 15px;
}

.conclusion-card {
  margin-top: 44px;
  border-radius: 20px;
  color: white;
  background: linear-gradient(120deg, #12345b, #176b87);
}

.conclusion-card .section-kicker {
  color: #a8e4e3;
}

.conclusion-text {
  max-width: 900px;
  color: rgba(255, 255, 255, .82);
  line-height: 1.9;
  font-size: 15px;
}

.pipeline-line {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin-top: 20px;
}

.page-footer {
  padding: 24px 0 0;
  text-align: center;
  color: #8a96a7;
  font-size: 12px;
  letter-spacing: .04em;
}

.page-footer span {
  margin: 0 7px;
}

@media (min-width: 900px) {
  .flow {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }

  .flow-part {
    flex: 1;
    flex-direction: row;
    min-width: 0;
  }

  .flow-node {
    min-height: 128px;
    padding: 12px 8px;
  }

  .flow-arrow {
    transform: rotate(-90deg);
    flex: 0 0 auto;
    margin: 0 2px;
  }

  .flow-part:last-child {
    flex: .9;
  }
}

@media (max-width: 599px) {
  .page-shell {
    padding: 14px 12px 26px;
  }

  .hero {
    min-height: 0;
    padding: 28px 22px;
    border-radius: 16px;
  }

  .hero-mark {
    display: none;
  }

  .section-block {
    margin-top: 32px;
  }

  .section-heading {
    align-items: start;
    flex-direction: column;
  }

  .metric-grid {
    grid-template-columns: 1fr 1fr;
  }

  .pipeline-line .q-chip {
    margin: 0;
  }
}
</style>
