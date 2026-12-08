<template>
  <q-page class="q-pa-md bg-grey-2">
    <div class="q-mx-auto" style="max-width: 1440px">
      <div class="row items-center justify-between q-mb-md">
        <div>
          <div class="text-h5 text-weight-bold">
            <q-icon name="ssid_chart" color="primary" class="q-mr-sm" />
            高頻量測技術知識庫
          </div>
          <div class="text-caption text-grey-7 q-mt-xs">
            Test Fixture Measurement｜PCB / PCIe / M.2 Signal Integrity
          </div>
        </div>
        <div class="row items-center q-gutter-sm">
          <q-badge :color="loading ? 'warning' : connected ? 'positive' : 'grey-7'" class="q-pa-sm">
            {{ loading ? "讀取中" : connected ? "Firebase 已連線" : "本機範例 / 尚未連線" }}
          </q-badge>
          <q-icon name="developer_board" size="34px" color="primary" />
        </div>
      </div>

      <div class="row q-col-gutter-sm q-mb-md">
        <div class="col-6 col-sm-3"><q-card flat bordered><q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">知識條目</div>
              <div class="text-h5 text-weight-bold text-primary">{{ filteredItems.length }}</div>
            </q-card-section></q-card></div>
        <div class="col-6 col-sm-3"><q-card flat bordered><q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">量測 SOP</div>
              <div class="text-h5 text-weight-bold">{{items.filter(x => x.category === '量測 SOP').length}}</div>
            </q-card-section></q-card></div>
        <div class="col-6 col-sm-3"><q-card flat bordered><q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">待驗證項目</div>
              <div class="text-h5 text-weight-bold text-orange">{{items.filter(x => x.status === '需驗證' || x.status ===
                '待整理').length }}</div>
            </q-card-section></q-card></div>
        <div class="col-6 col-sm-3"><q-card flat bordered><q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">已完成項目</div>
              <div class="text-h5 text-weight-bold text-positive">{{items.filter(x => x.status === '已完成').length}}
              </div>
            </q-card-section></q-card></div>
      </div>

      <q-card flat bordered class="q-mb-md">
        <q-card-section class="q-pa-sm">
          <div class="row items-center q-col-gutter-sm">
            <div class="col-12 col-md">
              <q-input v-model="keyword" dense outlined clearable placeholder="搜尋量測原理、夾具、校正、S-Parameter、PCIe、問題排除...">
                <template #prepend><q-icon name="search" /></template>
              </q-input>
            </div>
            <div class="col-12 col-sm-6 col-md-2">
              <q-select v-model="selectedCategory" dense outlined clearable :options="categories" label="知識分類" />
            </div>
            <div class="col-12 col-sm-6 col-md-2">
              <q-select v-model="selectedStatus" dense outlined clearable :options="statuses" label="資料狀態" />
            </div>
            <div class="col-12 col-md-auto">
              <div class="row items-center q-gutter-xs">
                <q-btn label="新增知識" icon="add" color="primary" unelevated @click="openAdd" />
                <q-btn label="匯出 JSON" icon="download" color="secondary" outline :disable="!items.length"
                  @click="exportJson" />
                <q-file v-model="importFile" accept=".json,application/json" dense outlined clearable label="匯入 JSON"
                  style="width: 140px" @update:model-value="importJson">
                  <template #prepend><q-icon name="upload_file" /></template>
                </q-file>
                <q-btn flat round icon="sync" color="primary" :loading="loading" @click="loadItems">
                  <q-tooltip>重新讀取 Firebase</q-tooltip>
                </q-btn>
              </div>
            </div>
          </div>
        </q-card-section>
        <q-separator />
        <q-tabs v-model="activeTab" align="left" dense inline-label outside-arrows mobile-arrows active-color="primary"
          indicator-color="primary" class="text-grey-8">
          <q-tab name="all" label="全部知識" icon="menu_book" />
          <q-tab name="fixture" label="測試夾具法" icon="developer_board" />
          <q-tab name="workflow" label="量測流程" icon="schema" />
          <q-tab name="analysis" label="數據分析" icon="query_stats" />
        </q-tabs>
      </q-card>

      <q-banner rounded class="bg-blue-1 text-blue-10 q-mb-md">
        <template #avatar><q-icon name="info" /></template>
        本知識庫以 VNA 量測「DUT + 測試夾具」的複合響應，再透過校正與去嵌入（De-embedding）將參考平面移至 DUT 端為主軸。
        範例內容為工程入門指引；實際頻率範圍、阻抗、治具尺寸與驗收門檻，仍須依 DUT 規格、校正方法及適用標準確認。
      </q-banner>

      <div class="row items-center justify-between q-mb-sm">
        <div class="text-subtitle2 text-weight-medium">{{ activeTitle }}</div>
        <div class="text-caption text-grey-7">顯示 {{ filteredItems.length }} 筆</div>
      </div>

      <div class="row q-col-gutter-md">
        <div v-for="item in filteredItems" :key="item.id" class="col-12 col-md-6 col-xl-4">
          <q-card flat bordered class="fit column">
            <q-card-section class="q-pb-sm">
              <div class="row items-start no-wrap">
                <div class="col">
                  <div class="text-caption text-grey-7">{{ item.code }} · {{ item.level }}</div>
                  <div class="text-subtitle1 text-weight-bold q-mt-xs">{{ item.title }}</div>
                  <div class="row q-gutter-xs q-mt-sm">
                    <q-badge color="indigo">{{ item.category }}</q-badge>
                    <q-badge :color="statusColor(item.status)">{{ item.status }}</q-badge>
                  </div>
                </div>
                <div class="row no-wrap">
                  <q-btn flat round dense size="sm" icon="visibility" color="secondary" @click="openDetail(item)" />
                  <q-btn flat round dense size="sm" icon="edit" color="primary" @click="openEdit(item)" />
                  <q-btn flat round dense size="sm" icon="delete" color="negative" @click="deleteItem(item)" />
                </div>
              </div>
            </q-card-section>
            <q-card-section class="q-pt-none col">
              <div class="text-body2">{{ item.summary }}</div>
              <div v-if="item.purpose" class="q-mt-sm text-body2">
                <span class="text-weight-medium">學習重點：</span>{{ item.purpose }}
              </div>
              <div v-if="item.steps.length" class="q-mt-md">
                <div class="text-caption text-grey-7 q-mb-xs">流程摘要</div>
                <ol class="q-my-none q-pl-md text-body2">
                  <li v-for="(step, i) in item.steps.slice(0, 3)" :key="i">{{ step }}</li>
                </ol>
                <div v-if="item.steps.length > 3" class="text-caption text-grey-6 q-mt-xs">另有 {{ item.steps.length - 3
                  }} 個步驟
                </div>
              </div>
              <div v-if="item.keywords" class="q-mt-md text-caption text-grey-7">
                <q-icon name="sell" class="q-mr-xs" />{{ item.keywords }}
              </div>
            </q-card-section>
            <q-separator />
            <q-card-actions align="between" class="text-caption text-grey-7">
              <span>{{ item.updatedAt ? new Date(item.updatedAt).toLocaleDateString() : '範例資料' }}</span>
              <span>{{ item.id }}</span>
            </q-card-actions>
          </q-card>
        </div>
      </div>

      <q-banner v-if="!filteredItems.length" rounded class="bg-grey-3 text-grey-8 q-mt-md">
        找不到符合條件的知識條目，請調整搜尋文字或分類。
      </q-banner>

      <q-card flat bordered class="q-mt-lg">
        <q-card-section>
          <div class="text-h6 text-weight-bold">測試夾具法標準量測流程</div>
          <div class="text-caption text-grey-7">建議作為工程 SOP 的主流程；依儀器、治具與 DUT 介面調整。</div>
          <q-timeline color="primary" layout="comfortable" class="q-mt-md">
            <q-timeline-entry title="1. 定義 DUT 與量測參考平面" subtitle="Test Plan">
              確認待測項目、頻率上限、單端 / 差分介面、系統阻抗、連接器與 DUT 參考平面。
            </q-timeline-entry>
            <q-timeline-entry title="2. 設計並製作測試夾具" subtitle="Fixture Design">
              規劃 VNA 同軸端、SMA / 2.92 mm Launch、傳輸線、接地回流路徑及 DUT 連接區；同步規劃 2x-Thru 或其他校驗結構。
            </q-timeline-entry>
            <q-timeline-entry title="3. VNA 校正與連接檢查" subtitle="Calibration">
              依量測端口與頻率選擇適用校正套件及 SOLT / TRL 等方法；校正面應與後續治具量測的連接面一致。
            </q-timeline-entry>
            <q-timeline-entry title="4. 量測治具與 DUT 組合" subtitle="Acquisition">
              量測並保存原始 Touchstone 檔、校正狀態、儀器設定、線纜配置、治具版本及重複量測結果。
            </q-timeline-entry>
            <q-timeline-entry title="5. Fixture De-embedding" subtitle="Reference Plane Translation">
              使用已表徵的治具模型或適用的 2x-Thru 流程移除治具影響，將參考平面移至 DUT 端；確認演算法假設成立。
            </q-timeline-entry>
            <q-timeline-entry title="6. 檢查結果與出具報告" subtitle="Validation & Report">
              檢查頻率範圍、阻抗基準、被動性 / 因果性、時域響應、重複性與量測不確定度，再依產品規格判定。
            </q-timeline-entry>
          </q-timeline>
        </q-card-section>
      </q-card>

      <q-dialog v-model="detailDialog">
        <q-card style="width: 100%; max-width: 900px">
          <q-card-section>
            <div class="row items-start justify-between">
              <div class="col">
                <div class="text-h6">{{ detailItem?.title }}</div>
                <div class="row q-gutter-xs q-mt-sm">
                  <q-badge color="indigo">{{ detailItem?.category }}</q-badge>
                  <q-badge :color="statusColor(detailItem?.status)">{{ detailItem?.status }}</q-badge>
                  <q-badge color="blue-grey">{{ detailItem?.level }}</q-badge>
                </div>
              </div>
              <q-btn flat round icon="close" v-close-popup />
            </div>
          </q-card-section>
          <q-separator />
          <q-card-section v-if="detailItem" class="q-gutter-md">
            <div>
              <div class="text-subtitle2">摘要</div>
              <div>{{ detailItem.summary }}</div>
            </div>
            <div v-if="detailItem.purpose">
              <div class="text-subtitle2">學習目的 / 原理</div>
              <div class="preserve-lines">{{ detailItem.purpose }}</div>
            </div>
            <div v-if="detailItem.steps.length">
              <div class="text-subtitle2">操作流程 / SOP</div>
              <ol class="q-my-none q-pl-lg">
                <li v-for="(s, i) in detailItem.steps" :key="i" class="q-mb-sm">{{ s }}</li>
              </ol>
            </div>
            <div v-if="detailItem.parameters">
              <div class="text-subtitle2">重要參數 / 公式</div>
              <pre class="knowledge-pre">{{ detailItem.parameters }}</pre>
            </div>
            <div v-if="detailItem.checks">
              <div class="text-subtitle2">檢查與判讀</div>
              <div class="preserve-lines">{{ detailItem.checks }}</div>
            </div>
            <div v-if="detailItem.troubleshooting">
              <div class="text-subtitle2">常見問題排除</div>
              <div class="preserve-lines">{{ detailItem.troubleshooting }}</div>
            </div>
            <div v-if="detailItem.note">
              <div class="text-subtitle2">注意事項 / 限制</div>
              <div class="preserve-lines">{{ detailItem.note }}</div>
            </div>
            <div v-if="detailItem.references">
              <div class="text-subtitle2">參考資料</div>
              <div class="preserve-lines">{{ detailItem.references }}</div>
            </div>
            <div v-if="detailItem.photos.length">
              <div class="text-subtitle2 q-mb-sm">圖片 / 波形網址</div>
              <div class="row q-col-gutter-sm">
                <div v-for="(url, i) in detailItem.photos" :key="i" class="col-6 col-sm-4">
                  <a :href="url" target="_blank" rel="noopener noreferrer">
                    <q-img :src="url" :ratio="4 / 3" fit="contain" class="rounded-borders bg-grey-2" />
                  </a>
                </div>
              </div>
            </div>
          </q-card-section>
          <q-card-actions align="right"><q-btn flat label="關閉" v-close-popup /><q-btn color="primary" label="編輯"
              @click="detailDialog = false; openEdit(detailItem)" /></q-card-actions>
        </q-card>
      </q-dialog>

      <q-dialog v-model="formDialog" persistent>
        <q-card style="width: 100%; max-width: 900px">
          <q-card-section>
            <div class="text-h6">{{ editingItem ? '編輯知識條目' : '新增知識條目' }}</div>
            <div class="text-caption text-grey-7">儲存後同步至 Firebase Realtime Database。</div>
          </q-card-section>
          <q-separator />
          <q-card-section class="q-gutter-md">
            <q-input v-model.trim="form.title" outlined label="知識標題" maxlength="150" />
            <div class="row q-col-gutter-sm">
              <div class="col-12 col-sm-4"><q-select v-model="form.category" outlined label="知識分類"
                  :options="categories" />
              </div>
              <div class="col-12 col-sm-4"><q-select v-model="form.status" outlined label="資料狀態" :options="statuses" />
              </div>
              <div class="col-12 col-sm-4"><q-select v-model="form.level" outlined label="技術程度" :options="levels" />
              </div>
            </div>
            <q-input v-model.trim="form.code" outlined label="條目編號（選填）" />
            <q-input v-model="form.summary" outlined type="textarea" autogrow label="內容摘要" />
            <q-input v-model="form.purpose" outlined type="textarea" autogrow label="量測原理 / 學習目的" />
            <div>
              <div class="row items-center justify-between q-mb-sm">
                <div class="text-subtitle2">量測步驟 / SOP</div><q-btn dense outline color="primary" icon="add" label="新增步驟"
                  @click="form.steps.push('')" />
              </div>
              <div v-for="(step, i) in form.steps" :key="i" class="row items-center q-col-gutter-sm q-mb-sm">
                <div class="col-auto text-caption">Step {{ i + 1 }}</div>
                <div class="col"><q-input v-model="form.steps[i]" dense outlined /></div>
                <div class="col-auto"><q-btn flat round dense color="negative" icon="delete"
                    :disable="form.steps.length === 1" @click="form.steps.splice(i, 1)" /></div>
              </div>
            </div>
            <q-input v-model="form.parameters" outlined type="textarea" autogrow label="重要參數 / 公式 / 儀器設定" />
            <q-input v-model="form.checks" outlined type="textarea" autogrow label="檢查項目 / 數據判讀 / 驗收依據" />
            <q-input v-model="form.troubleshooting" outlined type="textarea" autogrow label="常見問題排除" />
            <q-input v-model="form.note" outlined type="textarea" autogrow label="注意事項 / 適用限制" />
            <q-input v-model="form.keywords" outlined label="搜尋關鍵字（以逗號分隔）" />
            <q-input v-model="form.references" outlined type="textarea" autogrow label="參考標準 / 文件 / 網址" />
            <div>
              <div class="row items-center justify-between q-mb-sm">
                <div class="text-subtitle2">圖片 / 波形網址</div><q-btn dense outline color="primary" icon="add" label="新增網址"
                  @click="form.photos.push('')" />
              </div>
              <div v-for="(url, i) in form.photos" :key="i" class="row items-center q-col-gutter-sm q-mb-sm">
                <div class="col"><q-input v-model.trim="form.photos[i]" dense outlined clearable
                    :label="`圖片網址 ${i + 1}`" />
                </div>
                <div class="col-auto"><q-btn flat round dense color="negative" icon="delete"
                    :disable="form.photos.length === 1" @click="form.photos.splice(i, 1)" /></div>
              </div>
            </div>
          </q-card-section>
          <q-separator />
          <q-card-actions align="right" class="q-pa-md">
            <q-btn flat label="取消" v-close-popup />
            <q-btn color="primary" unelevated label="儲存並同步" :loading="saving" :disable="!form.title.trim() || saving"
              @click="saveItem" />
          </q-card-actions>
        </q-card>
      </q-dialog>
    </div>
  </q-page>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { db } from 'boot/firebase_job2026'
import { ref as dbRef, onValue, set, remove } from 'firebase/database'
import { useQuasar } from 'quasar'

const $q = useQuasar()
const FIREBASE_PATH = 'engineering-knowledge/high-frequency-measurement'
const categories = ['量測基礎', '測試夾具', '校正技術', '去嵌入技術', '差分量測', '高頻性能', 'PCIe / M.2', '量測 SOP', '數據分析', '問題排除']
const statuses = ['待整理', '進行中', '已完成', '需驗證']
const levels = ['入門', '中階', '進階']
const activeTab = ref('all')
const keyword = ref('')
const selectedCategory = ref(null)
const selectedStatus = ref(null)
const items = ref([])
const loading = ref(false)
const saving = ref(false)
const connected = ref(false)
const importFile = ref(null)
const formDialog = ref(false)
const detailDialog = ref(false)
const editingItem = ref(null)
const detailItem = ref(null)
let unsubscribe = null

const starterItems = [
  {
    id: 'HF-001', code: 'HF-001', title: '測試夾具法（Test Fixture Measurement）概論',
    category: '測試夾具', status: '已完成', level: '入門',
    summary: '當 VNA 無法直接連接 DUT 時，使用測試夾具建立儀器與 DUT 之間的電氣介面。量測結果通常同時包含治具與 DUT 的響應。',
    purpose: '測試夾具提供同軸連接器與非同軸 DUT 介面之間的轉接。高頻下，治具的插入損耗、阻抗不連續與反射可能掩蓋 DUT 本身特性，因此需表徵治具並視需要執行 De-embedding。',
    steps: ['定義 DUT 端的目標參考平面與量測頻率範圍。', '設計具有可重複連接介面、良好接地回流及受控阻抗的治具。', '在治具同軸端執行 VNA 校正，確認校正面位置。', '量測 DUT + Fixture 組合並保存原始 Touchstone 資料。', '取得治具模型，執行適用的去嵌入程序。', '檢查去嵌入後的結果及驗證結構，記錄不確定度與限制。'],
    parameters: '量測結果：Measured Network = Fixture A + DUT + Fixture B（網路串接關係，非一般純量相加）。\n常見輸出：S11 / S22（反射）、S21 / S12（傳輸）。\n差分量測常見 mixed-mode 參數：SDD11、SDD21、SCD21 等。\n檔案格式：Touchstone .s2p / .s4p / .sNp。',
    checks: '確認治具兩側介面、阻抗、線長、材料與疊構；確認量測頻寬及校正頻寬一致；檢查連接器扭力、線纜彎折與重複連接性；去嵌入後檢查時域阻抗、頻域響應與被動性。',
    troubleshooting: '若插入損耗異常，先檢查連接器、線纜、焊接與治具走線；若回波損耗差，檢查 Launch、阻抗轉換與接地回流；若去嵌入後出現非物理尖峰，檢查治具模型、端口順序、參考阻抗及演算法假設。',
    note: 'De-embedding 不能補救品質不佳或與 DUT 治具不匹配的治具模型。必須保存未去嵌入的原始量測檔與處理後檔案。',
    keywords: 'Test Fixture, DUT, VNA, S-Parameter, Reference Plane, De-embedding',
    references: 'IEEE Std 370-2020：PCB 與相關互連高頻電氣特性量測品質及治具相關建議（標準全文需依授權取得）。\nKeysight：De-Embedding and Embedding S-Parameter Networks Using a VNA。',
    photos: []
  },
  {
    id: 'HF-002', code: 'HF-002', title: 'VNA 校正：SOLT 與 TRL',
    category: '校正技術', status: '進行中', level: '中階',
    summary: '校正用來降低 VNA 測量系統誤差，並建立明確的量測參考平面。SOLT 與 TRL 適用條件不同，需依校正標準與治具結構選擇。',
    purpose: 'SOLT 使用 Short、Open、Load、Thru 標準；TRL 使用 Thru、Reflect、Line 標準。PCB 傳輸線環境中，TRL 可利用與被測線路相近的傳輸媒介建立參考平面，但需符合其頻率與線長條件。',
    steps: ['確認 VNA 端口數、頻率範圍及測試線纜狀態。', '選擇與連接器型式及頻率範圍相符的校正套件。', '依儀器指示連接標準件，避免接觸面污染與過度扭力。', '完成校正後量測驗證件或已知 Thru，確認校正品質。', '記錄校正類型、校正面、日期、套件序號與設定。'],
    parameters: 'SOLT：Short / Open / Load / Thru。\nTRL：Thru / Reflect / Line。\n需記錄：Start / Stop Frequency、Points、IF Bandwidth、Source Power、Averaging、Port Impedance。',
    checks: '校正標準件頻率規格需涵蓋量測頻段；校正面需與測試接線規劃一致；校正後驗證件的結果應符合實驗室程序或儀器規範。',
    troubleshooting: '校正後結果漂移：檢查線纜移動、接頭磨損、溫度與重新連接；高頻端波紋：檢查校正件頻寬、接頭品質及線纜穩定度。',
    note: 'SOLT / TRL 不是可任意互換的選項。TRL 的 Line 長度需在目標頻段提供適當相位差，Reflect 標準也須符合方法假設。',
    keywords: 'VNA Calibration, SOLT, TRL, Thru, Reflect, Line',
    references: '依 VNA 廠牌校正手冊、校正套件定義及實驗室校正程序執行。',
    photos: []
  },
  {
    id: 'HF-003', code: 'HF-003', title: '2x-Thru 去嵌入法',
    category: '去嵌入技術', status: '需驗證', level: '進階',
    summary: '2x-Thru 是常見的治具表徵方法：製作兩段與 DUT 測試治具相對應的結構，端對端連接形成 Thru 標準，再由量測資料萃取治具模型。',
    purpose: '2x-Thru 方法通常假設兩半治具在電氣上對稱，且其阻抗、延遲與損耗能代表 DUT 測試結構的治具部分。若左右治具不對稱或標準結構與 DUT 治具不匹配，去嵌入誤差會增加。',
    steps: ['設計 DUT 測試板及對應的 2x-Thru 校驗板 / 結構。', '確認兩半治具的疊構、線寬、線距、Launch 與加工條件一致。', '在治具外側校正面量測 2x-Thru 的 S 參數。', '依支援的 IEEE 370 / 廠商演算法執行治具分割與模型萃取。', '量測 DUT + Fixture，套用治具模型執行 De-embedding。', '使用已知驗證結構或獨立方法交叉確認結果。'],
    parameters: '核心假設：左右半治具具有足夠的對稱性；2x-Thru 與 DUT 測試治具具有相同介質與可比的阻抗、延遲、損耗。\n常見資料：2x-Thru S-parameters、DUT+Fixture S-parameters、Fixture A / B 模型。',
    checks: '確認治具分割位置是否對應 DUT 參考平面；檢查左右半治具是否對稱；確認頻率範圍、端口定義、參考阻抗與資料格式一致。',
    troubleshooting: '結果不連續或出現不合理增益：先檢查 2x-Thru 與 DUT fixture 是否同板材 / 同疊構、端口方向與接線是否一致，再檢查演算法與對稱假設。',
    note: 'IEEE 370 包含 2x-Thru、1x-Reflect 等去嵌入方法及相關品質檢查。實際演算法與合格門檻請依標準版本、軟體實作及專案規範確認。',
    keywords: '2x-Thru, IEEE 370, AFR, Fixture Split, De-embedding',
    references: 'IEEE Std 370-2020；Keysight Automatic Fixture Removal / Differential Interconnect Characterization。',
    photos: []
  },
  {
    id: 'HF-004', code: 'HF-004', title: '差分 S-Parameter 與 Mixed-Mode 參數',
    category: '差分量測', status: '進行中', level: '中階',
    summary: '差分通道通常由兩條訊號線構成。透過單端多埠 S 參數轉換成 mixed-mode 參數，可分析差分傳輸、差分反射與差模 / 共模轉換。',
    purpose: '差分量測需明確定義正負端口配對、端口順序及參考阻抗。常見參數包括 SDD21（差分插入傳輸）、SDD11（差分回波）、SCD21（差模轉共模傳輸）。',
    steps: ['確認 VNA 支援的多埠量測能力與校正方式。', '將 P / N 訊號端口依一致規則配對並完成校正。', '量測並保存完整單端 S 參數矩陣。', '依軟體定義轉換為 mixed-mode S parameters。', '檢查差分插入損耗、回波損耗及模式轉換。'],
    parameters: 'SDD21：差分輸入至差分輸出的傳輸。\nSDD11：差分輸入端反射。\nSCD21：差分輸入至共模輸出的模式轉換（命名方向需確認軟體定義）。\n差分參考阻抗常見 85 Ω 或 100 Ω，必須以 DUT 規格為準。',
    checks: '確認 P/N 端口映射、極性、端口阻抗及 mixed-mode 轉換慣例；確認治具的 P/N 幾何對稱性與接地回流。',
    troubleshooting: '差分結果不對稱：檢查 P/N 走線、連接器 pin mapping、端口順序與焊接；模式轉換偏高：檢查差分對不平衡、過孔、參考平面與 Launch。',
    note: '不要僅憑參數名稱推斷矩陣方向；不同軟體的端口排列與 mixed-mode 定義需逐一確認。',
    keywords: 'Mixed Mode, SDD11, SDD21, SCD21, Differential, Common Mode',
    references: 'VNA 廠商 mixed-mode S-parameter 文件；適用產品介面規範。',
    photos: []
  },
  {
    id: 'HF-005', code: 'HF-005', title: 'Insertion Loss 與 Return Loss 判讀',
    category: '高頻性能', status: '已完成', level: '入門',
    summary: 'Insertion Loss 主要描述訊號通過通道後的傳輸衰減；Return Loss 描述因阻抗不連續而返回訊號源的反射程度。',
    purpose: '對差分通道常以 SDD21 評估差分插入損耗，以 SDD11 評估差分回波損耗。判定時須確認 dB 正負號慣例、參考阻抗、頻率範圍及測試參考平面。',
    steps: ['確認測試是單端或差分，以及對應 S 參數。', '確認曲線的 dB 定義與顯示格式。', '依頻率讀取 IL / RL 數值。', '將曲線與產品規格 Mask 或限值比較。', '保留原始與去嵌入後曲線，註明參考平面。'],
    parameters: 'Insertion Loss 常以 -20 log10(|S21|) 表示正值衰減；VNA S21 曲線本身通常以 20 log10(|S21|) 顯示為負 dB。\nReturn Loss 常以 -20 log10(|Γ|) 表示正值；S11 曲線通常顯示 20 log10(|S11|) 為負 dB。\n請確認報告採用哪一種顯示慣例。',
    checks: '確認規格使用的是 SDD21 / SDD11 或其他定義；比較前確認 reference impedance、fixture removal、頻率範圍與平滑設定。',
    troubleshooting: 'IL 過大：檢查材料損耗、銅箔粗糙度、走線長度、連接器與治具損耗；RL 不佳：檢查阻抗不連續、Launch、過孔與端接。',
    note: '不同規格文件可能以負值 S21 / S11 或正值 Loss 表示，不能直接將數值符號混用。',
    keywords: 'Insertion Loss, Return Loss, SDD21, SDD11, Attenuation, Reflection',
    references: '產品介面規格及 VNA 廠商 S-parameter measurement guide。',
    photos: []
  },
  {
    id: 'HF-006', code: 'HF-006', title: 'PCIe / M.2 高頻量測規劃',
    category: 'PCIe / M.2', status: '需驗證', level: '進階',
    summary: 'PCIe / M.2 通道量測需將連接器、PCB 走線、過孔與測試治具納入完整通道觀念，並明確定義規格要求與量測參考平面。',
    purpose: '依專案要求量測差分阻抗、Insertion Loss、Return Loss、串音及 Intra-Pair Skew。不同規格版本、元件類型及測試方法可能有不同限值與適用條件。',
    steps: ['確認 PCIe 世代、M.2 外形 / 連接器及適用規格版本。', '建立 DUT / Fixture / Connector 的量測邊界與參考平面。', '規劃差分多埠 VNA 量測與治具去嵌入結構。', '取得並檢查 SDD11、SDD21、NEXT 相關參數及時域結果。', '依客戶規格逐項比對，記錄頻率、單位、門檻與測試條件。'],
    parameters: '建議報告欄位：PCIe Generation、Specification Revision、DUT ID、Fixture ID、VNA Model、Calibration Method、Frequency Span、Differential Z0、Port Map、De-embedding Method。\n差分阻抗需依專案指定值；不得將某一 PCIe / M.2 版本的阻抗或損耗門檻直接套用到其他版本。',
    checks: '每一項規格均需記錄原文條款、適用對象、測試方法、參考平面、頻率區間、單位及判定條件。Connector 與 PCB channel 的要求需分開確認。',
    troubleshooting: '若客戶數據與實驗室數據不一致，優先比對 fixture、校正面、去嵌入演算法、差分阻抗設定、端口 mapping、頻率點數及量測線纜。',
    note: '本條目為量測規劃框架，不提供未經確認的 PCIe Gen4 / Gen5 通用 Pass / Fail 數值。請以專案指定的正式規格版本及客戶文件為準。',
    keywords: 'PCIe Gen4, PCIe Gen5, M.2, Differential Impedance, NEXT, Skew',
    references: 'PCI Express Base Specification / M.2 Specification（依專案指定版本）；IEEE 370-2020。',
    photos: []
  }
]

const emptyForm = () => ({
  title: '', code: '', category: '測試夾具', status: '待整理', level: '入門',
  summary: '', purpose: '', steps: [''], parameters: '', checks: '',
  troubleshooting: '', note: '', keywords: '', references: '', photos: ['']
})
const form = ref(emptyForm())

const activeTitle = computed(() => ({
  all: '全部知識條目',
  fixture: '測試夾具法相關知識',
  workflow: '量測流程與 SOP',
  analysis: '高頻數據分析'
}[activeTab.value]))

const filteredItems = computed(() => {
  const q = keyword.value.trim().toLowerCase()
  return items.value.filter(item => {
    const tabMatch = activeTab.value === 'all'
      || (activeTab.value === 'fixture' && ['測試夾具', '去嵌入技術', '校正技術'].includes(item.category))
      || (activeTab.value === 'workflow' && item.category === '量測 SOP')
      || (activeTab.value === 'analysis' && ['數據分析', '高頻性能', '差分量測'].includes(item.category))
    const categoryMatch = !selectedCategory.value || item.category === selectedCategory.value
    const statusMatch = !selectedStatus.value || item.status === selectedStatus.value
    const text = [item.title, item.code, item.category, item.summary, item.purpose,
    item.steps.join(' '), item.parameters, item.checks, item.troubleshooting,
    item.note, item.keywords, item.references].join(' ').toLowerCase()
    return tabMatch && categoryMatch && statusMatch && (!q || text.includes(q))
  }).sort((a, b) => String(a.code).localeCompare(String(b.code)))
})

function normalize(raw, key) {
  return {
    ...emptyForm(), ...raw,
    id: String(raw?.id || key || ''),
    steps: Array.isArray(raw?.steps) ? raw.steps.map(String).filter(Boolean) : [],
    photos: Array.isArray(raw?.photos) ? raw.photos.map(String).filter(Boolean) : [],
    updatedAt: Number(raw?.updatedAt) || 0
  }
}
function statusColor(status) {
  return ({ '待整理': 'grey-7', '進行中': 'orange', '已完成': 'positive', '需驗證': 'deep-orange' })[status] || 'grey'
}
function loadItems() {
  loading.value = true
  if (unsubscribe) unsubscribe()
  unsubscribe = onValue(dbRef(db, FIREBASE_PATH), snapshot => {
    const data = snapshot.val()
    if (data && Object.keys(data).length) {
      items.value = Object.entries(data).map(([key, value]) => normalize(value, key)).filter(x => x.title)
    } else {
      items.value = starterItems.map(x => normalize(x, x.id))
    }
    connected.value = true
    loading.value = false
  }, error => {
    console.error(error)
    connected.value = false
    loading.value = false
    items.value = starterItems.map(x => normalize(x, x.id))
    $q.notify({ type: 'warning', message: 'Firebase 讀取失敗，已顯示內建範例資料。' })
  })
}
function openAdd() {
  editingItem.value = null
  form.value = emptyForm()
  formDialog.value = true
}
function openEdit(item) {
  editingItem.value = item
  form.value = {
    ...emptyForm(), ...item,
    steps: item.steps.length ? [...item.steps] : [''],
    photos: item.photos.length ? [...item.photos] : ['']
  }
  formDialog.value = true
}
function openDetail(item) {
  detailItem.value = item
  detailDialog.value = true
}
async function saveItem() {
  if (!form.value.title.trim() || saving.value) return
  saving.value = true
  const id = editingItem.value?.id || `hf-${Date.now()}`
  const data = {
    ...form.value, id,
    steps: form.value.steps.map(x => x.trim()).filter(Boolean),
    photos: form.value.photos.map(x => x.trim()).filter(x => /^https?:\/\//i.test(x)),
    updatedAt: Date.now()
  }
  try {
    await set(dbRef(db, `${FIREBASE_PATH}/${id}`), data)
    formDialog.value = false
    $q.notify({ type: 'positive', message: '知識條目已儲存並同步 Firebase。' })
  } catch (error) {
    $q.notify({ type: 'negative', message: `儲存失敗：${error.message}` })
  } finally {
    saving.value = false
  }
}
function deleteItem(item) {
  $q.dialog({
    title: '確認刪除', message: `確定刪除「${item.title}」？`,
    cancel: true, persistent: true, ok: { label: '刪除', color: 'negative' }
  }).onOk(async () => {
    try {
      await remove(dbRef(db, `${FIREBASE_PATH}/${item.id}`))
      items.value = items.value.filter(x => x.id !== item.id)
      $q.notify({ type: 'positive', message: '知識條目已刪除。' })
    } catch (error) {
      $q.notify({ type: 'negative', message: `刪除失敗：${error.message}` })
    }
  })
}
function exportJson() {
  const blob = new Blob([JSON.stringify(items.value, null, 2)], { type: 'application/json;charset=utf-8' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = 'high-frequency-measurement-knowledge.json'
  a.click()
  URL.revokeObjectURL(url)
}
async function importJson(file) {
  if (!file) return
  try {
    const parsed = JSON.parse(await file.text())
    if (!Array.isArray(parsed)) throw new Error('JSON 最外層必須是陣列')
    const payload = {}
    parsed.forEach((raw, i) => {
      const item = normalize(raw, raw.id || `import-${i + 1}`)
      if (item.title) payload[item.id] = { ...item, updatedAt: Date.now() }
    })
    if (!Object.keys(payload).length) throw new Error('沒有可匯入的有效資料')
    $q.dialog({
      title: '確認匯入', message: `即將以 ${Object.keys(payload).length} 筆資料覆蓋此知識庫路徑。請先匯出備份。`,
      cancel: true, persistent: true, ok: { label: '確認覆蓋', color: 'negative' }
    }).onOk(async () => {
      try {
        await set(dbRef(db, FIREBASE_PATH), payload)
        $q.notify({ type: 'positive', message: 'JSON 匯入完成。' })
      } catch (error) {
        $q.notify({ type: 'negative', message: `匯入失敗：${error.message}` })
      } finally { importFile.value = null }
    }).onCancel(() => { importFile.value = null })
  } catch (error) {
    importFile.value = null
    $q.notify({ type: 'negative', message: `JSON 格式錯誤：${error.message}` })
  }
}
onMounted(loadItems)
onUnmounted(() => { if (unsubscribe) unsubscribe() })
</script>

<style scoped>
.preserve-lines {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

.knowledge-pre {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  background: #f5f5f5;
  padding: 12px;
  border-radius: 6px;
  font-family: inherit;
  font-size: 14px;
}
</style>
