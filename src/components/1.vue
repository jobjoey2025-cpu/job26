<template>
  <q-page class="q-pa-md bg-grey-2">
    <div class="q-mx-auto" style="max-width: 1280px">
      <!-- Header -->
      <div class="row items-center justify-between q-mb-md">
        <div>
          <div class="text-h5 text-weight-bold">
            <q-icon name="menu_book" color="primary" class="q-mr-sm" />
            Protel 操作手冊
          </div>
          <div class="text-caption text-grey-7 q-mt-xs">
            Firebase Realtime Database：{{ FIREBASE_PATH }}
          </div>
        </div>
        <div class="row items-center q-gutter-sm">
          <q-badge :color="loading ? 'warning' : connected ? 'positive' : 'negative'" class="q-pa-sm">
            {{ loading ? "讀取中" : connected ? "Firebase 已連線" : "尚未連線" }}
          </q-badge>
          <q-icon name="developer_board" size="34px" color="primary" />
        </div>
      </div>

      <!-- Summary -->
      <div class="row q-col-gutter-sm q-mb-md">
        <div class="col-6 col-sm-3">
          <q-card flat bordered><q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">今日新增 SOP</div>
              <div class="text-h5 text-weight-bold text-primary">{{ todayCount }}</div>
            </q-card-section></q-card>
        </div>
        <div class="col-6 col-sm-3">
          <q-card flat bordered><q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">手冊總數</div>
              <div class="text-h5 text-weight-bold">{{ items.length }}</div>
            </q-card-section></q-card>
        </div>
        <div class="col-6 col-sm-3">
          <q-card flat bordered><q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">待整理 / 需驗證</div>
              <div class="text-h5 text-weight-bold text-orange">{{ pendingCount }}</div>
            </q-card-section></q-card>
        </div>
        <div class="col-6 col-sm-3">
          <q-card flat bordered><q-card-section class="q-pa-sm">
              <div class="text-caption text-grey-7">已完成 SOP</div>
              <div class="text-h5 text-weight-bold text-positive">{{ completedCount }}</div>
            </q-card-section></q-card>
        </div>
      </div>

      <!-- Search and actions -->
      <q-card flat bordered class="q-mb-md">
        <q-card-section class="q-pa-sm">
          <div class="row items-center q-col-gutter-sm">
            <div class="col-12 col-md">
              <q-input v-model="keyword" dense outlined clearable placeholder="搜尋標題、操作步驟、快捷鍵、問題或專案...">
                <template #prepend><q-icon name="search" /></template>
              </q-input>
            </div>
            <div class="col-12 col-sm-6 col-md-2">
              <q-input v-model="selectedDate" dense outlined clearable type="date" label="指定日期" stack-label />
            </div>
            <div class="col-12 col-sm-6 col-md-2">
              <q-select v-model="selectedVersion" dense outlined clearable :options="versionOptions" label="軟體版本" />
            </div>
            <div class="col-12 col-md-auto">
              <div class="row items-center q-gutter-xs">
                <q-btn label="今天" icon="today" color="primary" outline @click="selectedDate = today" />
                <q-btn label="新增手冊" icon="add" color="primary" unelevated :disable="loading || saving"
                  @click="openAddDialog" />
                <q-btn label="匯出 JSON" icon="download" color="secondary" outline :disable="!items.length"
                  @click="exportJson" />
                <q-file v-model="importFile" accept=".json,application/json" dense outlined clearable label="匯入 JSON"
                  style="width: 145px" :disable="loading || saving" @update:model-value="handleImportFile">
                  <template #prepend><q-icon name="upload_file" /></template>
                </q-file>
                <q-btn flat round icon="sync" color="primary" :loading="loading" :disable="saving" @click="loadItems">
                  <q-tooltip>重新讀取 Firebase</q-tooltip>
                </q-btn>
              </div>
            </div>
          </div>
        </q-card-section>
        <q-separator />
        <q-tabs v-model="selectedCategory" align="left" dense inline-label outside-arrows mobile-arrows
          active-color="primary" indicator-color="primary" class="text-grey-8">
          <q-tab name="all" label="全部分類" />
          <q-tab v-for="category in categories" :key="category" :name="category" :label="category" />
        </q-tabs>
      </q-card>

      <!-- List heading -->
      <div class="row items-center justify-between q-mb-sm">
        <div class="text-subtitle2 text-weight-medium">
          {{ selectedDate ? `${selectedDate} 操作手冊` : selectedCategory === "all" ? "所有操作手冊" : selectedCategory }}
        </div>
        <div class="text-caption text-grey-7">
          顯示 {{ filteredItems.length }} / {{ items.length }} 筆
        </div>
      </div>

      <q-banner v-if="!loading && !items.length" rounded class="bg-blue-1 text-blue-10 q-mb-md">
        Firebase 目前沒有操作手冊，請按「新增手冊」建立第一筆 SOP。
      </q-banner>
      <q-banner v-else-if="!loading && !filteredItems.length" rounded class="bg-grey-3 text-grey-8 q-mb-md">
        找不到符合條件的手冊，請調整搜尋文字、日期、版本或分類。
      </q-banner>

      <!-- Manual cards -->
      <div class="row q-col-gutter-md">
        <div v-for="item in filteredItems" :key="item.id" class="col-12 col-sm-6 col-lg-4">
          <q-card flat bordered class="fit column">
            <q-card-section class="q-pb-sm">
              <div class="row items-start no-wrap">
                <div class="col">
                  <div class="text-caption text-grey-7">
                    <q-icon name="calendar_today" class="q-mr-xs" />
                    {{ item.date || "未設定日期" }}
                  </div>
                  <div class="text-subtitle1 text-weight-bold q-mt-xs">{{ item.title }}</div>
                  <div class="row q-gutter-xs q-mt-sm">
                    <q-badge color="indigo">{{ item.version || "未設定版本" }}</q-badge>
                    <q-badge :color="categoryColor(item.category)">{{ item.category || "未分類" }}</q-badge>
                    <q-badge :color="statusColor(item.status)">{{ item.status || "未設定狀態" }}</q-badge>
                  </div>
                </div>
                <div class="row no-wrap">
                  <q-btn flat round dense size="sm" icon="visibility" color="secondary"
                    @click="openDetailDialog(item)"><q-tooltip>查看手冊</q-tooltip></q-btn>
                  <q-btn flat round dense size="sm" icon="edit" color="primary" :disable="saving"
                    @click="openEditDialog(item)"><q-tooltip>編輯手冊</q-tooltip></q-btn>
                  <q-btn flat round dense size="sm" icon="delete" color="negative" :disable="saving"
                    @click="deleteItem(item)"><q-tooltip>刪除手冊</q-tooltip></q-btn>
                </div>
              </div>
            </q-card-section>

            <q-card-section class="q-pt-none col">
              <div v-if="item.project" class="text-caption text-grey-7 q-mb-sm">
                <q-icon name="folder_open" class="q-mr-xs" />{{ item.project }}
              </div>
              <div v-if="item.purpose" class="text-body2 q-mb-sm">
                <span class="text-weight-medium">操作目的：</span>{{ item.purpose }}
              </div>
              <div v-if="item.steps.length" class="q-mt-sm">
                <div class="text-caption text-grey-7 q-mb-xs">操作步驟（{{ item.steps.length }}）</div>
                <ol class="q-my-none q-pl-md text-body2">
                  <li v-for="(step, index) in item.steps.slice(0, 3)" :key="index">{{ step }}</li>
                </ol>
                <div v-if="item.steps.length > 3" class="text-caption text-grey-6 q-mt-xs">
                  另有 {{ item.steps.length - 3 }} 個步驟，請開啟詳細內容查看
                </div>
              </div>
              <div v-if="item.parameters" class="bg-grey-2 rounded-borders q-pa-sm q-mt-md">
                <div class="text-caption text-grey-7 q-mb-xs">設定參數 / 快捷鍵</div>
                <div class="text-body2 preserve-lines">{{ item.parameters }}</div>
              </div>
              <div v-if="item.photos.length" class="q-mt-md">
                <div class="text-caption text-grey-7 q-mb-sm">
                  <q-icon name="photo_library" class="q-mr-xs" />操作截圖（{{ item.photos.length }}）
                </div>
                <div class="row q-col-gutter-sm">
                  <div v-for="(photo, index) in item.photos.slice(0, 3)" :key="`${item.id}-photo-${index}`"
                    class="col-4">
                    <a :href="photo" target="_blank" rel="noopener noreferrer" class="block">
                      <q-img :src="photo" :ratio="1" fit="cover" class="rounded-borders cursor-pointer">
                        <template #error>
                          <div class="absolute-full flex flex-center bg-grey-3 text-grey-7">
                            <q-icon name="broken_image" size="28px" />
                          </div>
                        </template>
                      </q-img>
                    </a>
                  </div>
                </div>
              </div>
              <div v-if="item.troubleshooting" class="q-mt-md text-body2">
                <span class="text-weight-medium">問題排除：</span>{{ item.troubleshooting }}
              </div>
              <div v-if="item.note" class="bg-grey-2 rounded-borders q-pa-sm q-mt-md">
                <div class="text-caption text-grey-7 q-mb-xs">
                  <q-icon name="sticky_note_2" class="q-mr-xs" />注意事項
                </div>
                <div class="text-body2 preserve-lines">{{ item.note }}</div>
              </div>
            </q-card-section>
            <q-separator />
            <q-card-actions align="between" class="text-caption text-grey-7">
              <span><q-icon name="signal_cellular_alt" class="q-mr-xs" />{{ item.difficulty || "未設定難度" }}</span>
              <span>{{ item.id }}</span>
            </q-card-actions>
          </q-card>
        </div>
      </div>

      <!-- Add / Edit dialog -->
      <q-dialog v-model="recordDialog" persistent>
        <q-card style="width: 100%; max-width: 760px">
          <q-card-section>
            <div class="text-h6">{{ editingItem ? "編輯操作手冊" : "新增操作手冊" }}</div>
            <div class="text-caption text-grey-7 q-mt-xs">儲存後會立即同步至 Firebase。</div>
          </q-card-section>
          <q-separator />
          <q-card-section class="q-gutter-md">
            <q-input v-model.trim="form.title" label="操作標題" outlined autofocus maxlength="120" counter
              :rules="[v => !!v || '請輸入操作標題']" />
            <div class="row q-col-gutter-sm">
              <div class="col-12 col-sm-6">
                <q-input v-model="form.date" label="紀錄日期" type="date" outlined stack-label />
              </div>
              <div class="col-12 col-sm-6">
                <q-select v-model="form.version" label="軟體版本" outlined :options="versionOptions" />
              </div>
            </div>
            <div class="row q-col-gutter-sm">
              <div class="col-12 col-sm-4">
                <q-select v-model="form.category" label="功能分類" outlined :options="categories" />
              </div>
              <div class="col-12 col-sm-4">
                <q-select v-model="form.status" label="操作狀態" outlined :options="statuses" />
              </div>
              <div class="col-12 col-sm-4">
                <q-select v-model="form.difficulty" label="操作難度" outlined :options="difficulties" />
              </div>
            </div>
            <q-input v-model.trim="form.project" label="相關 PCB 專案（選填）" outlined clearable maxlength="120">
              <template #prepend><q-icon name="folder_open" /></template>
            </q-input>
            <q-input v-model="form.purpose" label="操作目的" type="textarea" autogrow outlined maxlength="1500" />
            <div>
              <div class="row items-center justify-between q-mb-sm">
                <div class="text-subtitle2">操作步驟 SOP</div>
                <q-btn dense outline color="primary" icon="add" label="新增步驟" @click="addStep" />
              </div>
              <div v-for="(step, index) in form.steps" :key="`step-${index}`"
                class="row items-center q-col-gutter-sm q-mb-sm">
                <div class="col-auto text-caption text-grey-7" style="width: 54px">Step {{ index + 1 }}</div>
                <div class="col">
                  <q-input v-model="form.steps[index]" dense outlined :placeholder="`輸入第 ${index + 1} 個操作步驟`" />
                </div>
                <div class="col-auto">
                  <q-btn flat round dense color="negative" icon="delete" :disable="form.steps.length === 1"
                    @click="removeStep(index)">
                    <q-tooltip>移除此步驟</q-tooltip>
                  </q-btn>
                </div>
              </div>
            </div>
            <q-input v-model="form.parameters" label="設定參數 / 選單路徑 / 快捷鍵" type="textarea" autogrow outlined
              maxlength="3000" placeholder="例如：Design > Rules；Net = GND；快捷鍵..." />
            <!-- Each screenshot has its own URL input -->
            <div>
              <div class="row items-center justify-between q-mb-sm">
                <div class="text-subtitle2"><q-icon name="photo_library" class="q-mr-xs" />操作截圖網址</div>
                <q-btn dense outline color="primary" icon="add" label="新增截圖" @click="addPhotoInput" />
              </div>
              <div v-for="(photo, index) in form.photos" :key="`photo-input-${index}`"
                class="row items-center q-col-gutter-sm q-mb-sm">
                <div class="col">
                  <q-input v-model.trim="form.photos[index]" dense outlined clearable :label="`截圖 ${index + 1} 網址`"
                    placeholder="https://example.com/screenshot.png" />
                </div>
                <div class="col-auto">
                  <q-btn flat round dense color="negative" icon="delete" :disable="form.photos.length === 1"
                    @click="removePhotoInput(index)">
                    <q-tooltip>移除此截圖欄位</q-tooltip>
                  </q-btn>
                </div>
              </div>
              <div v-if="photoLinksPreview.length" class="row q-col-gutter-sm q-mt-xs">
                <div v-for="(photo, index) in photoLinksPreview" :key="`preview-${index}`" class="col-4">
                  <q-img :src="photo" :ratio="4 / 3" fit="contain" class="rounded-borders bg-grey-2" />
                </div>
              </div>
            </div>
            <q-input v-model="form.troubleshooting" label="問題排除 / 常見錯誤" type="textarea" autogrow outlined
              maxlength="3000" />
            <q-input v-model="form.note" label="注意事項 / 技術補充" type="textarea" autogrow outlined maxlength="2000" />
          </q-card-section>
          <q-separator />
          <q-card-actions align="right" class="q-pa-md">
            <q-btn flat label="取消" color="grey-7" v-close-popup />
            <q-btn unelevated label="儲存並同步" color="primary" :loading="saving" :disable="!form.title.trim() || saving"
              @click="saveItem" />
          </q-card-actions>
        </q-card>
      </q-dialog>

      <!-- Detail dialog -->
      <q-dialog v-model="detailDialog">
        <q-card style="width: 100%; max-width: 760px">
          <q-card-section>
            <div class="row items-start justify-between">
              <div class="col">
                <div class="text-h6">{{ detailItem?.title }}</div>
                <div class="row q-gutter-xs q-mt-sm">
                  <q-badge color="indigo">{{ detailItem?.version }}</q-badge>
                  <q-badge :color="categoryColor(detailItem?.category)">{{ detailItem?.category }}</q-badge>
                  <q-badge :color="statusColor(detailItem?.status)">{{ detailItem?.status }}</q-badge>
                </div>
              </div>
              <q-btn flat round icon="close" v-close-popup />
            </div>
          </q-card-section>
          <q-separator />
          <q-card-section v-if="detailItem" class="q-gutter-md">
            <div>
              <div class="text-caption text-grey-7">日期 / 專案</div>
              {{ detailItem.date || "未設定" }} ／ {{ detailItem.project || "未設定" }}
            </div>
            <div v-if="detailItem.purpose">
              <div class="text-subtitle2 q-mb-xs">操作目的</div>
              <div class="preserve-lines">{{ detailItem.purpose }}</div>
            </div>
            <div>
              <div class="text-subtitle2 q-mb-xs">操作步驟 SOP</div>
              <ol class="q-my-none q-pl-lg">
                <li v-for="(step, index) in detailItem.steps" :key="index" class="q-mb-sm">{{ step }}</li>
              </ol>
              <div v-if="!detailItem.steps.length" class="text-grey-6">尚未填寫操作步驟</div>
            </div>
            <div v-if="detailItem.parameters">
              <div class="text-subtitle2 q-mb-xs">設定參數 / 快捷鍵</div>
              <div class="preserve-lines">{{ detailItem.parameters }}</div>
            </div>
            <div v-if="detailItem.photos.length">
              <div class="text-subtitle2 q-mb-sm">操作截圖</div>
              <div class="row q-col-gutter-sm">
                <div v-for="(photo, index) in detailItem.photos" :key="index" class="col-6 col-sm-4">
                  <a :href="photo" target="_blank" rel="noopener noreferrer">
                    <q-img :src="photo" :ratio="4 / 3" fit="contain" class="rounded-borders bg-grey-2" />
                  </a>
                </div>
              </div>
            </div>
            <div v-if="detailItem.troubleshooting">
              <div class="text-subtitle2 q-mb-xs">問題排除</div>
              <div class="preserve-lines">{{ detailItem.troubleshooting }}</div>
            </div>
            <div v-if="detailItem.note">
              <div class="text-subtitle2 q-mb-xs">注意事項</div>
              <div class="preserve-lines">{{ detailItem.note }}</div>
            </div>
          </q-card-section>
          <q-card-actions align="right" class="q-pa-md">
            <q-btn flat label="關閉" color="grey-7" v-close-popup />
            <q-btn unelevated label="編輯此手冊" color="primary" @click="detailDialog = false; openEditDialog(detailItem)" />
          </q-card-actions>
        </q-card>
      </q-dialog>
    </div>
  </q-page>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from "vue";
import { db } from "boot/firebase_job2026";
import { ref as dbRef, onValue, set, remove } from "firebase/database";
import { useQuasar } from "quasar";

const $q = useQuasar();

// 請確認此路徑符合 Firebase Realtime Database 規劃。
const FIREBASE_PATH = "pc-software-config/protel_manual_records";

const categories = [
  "Protel 98", "Protel 99 SE", "PCB Layout", "PAD / VIA",
  "Polygon", "NET / GND", "DRC", "Layer", "Gerber",
  "Shortcut", "Troubleshooting", "PCIe / M.2", "其他",
];
const versionOptions = ["Protel 98", "Protel 99 SE", "通用"];
const statuses = ["待整理", "進行中", "已完成", "需驗證", "暫停"];
const difficulties = ["簡單", "中等", "困難"];

const items = ref([]);
const loading = ref(false);
const saving = ref(false);
const connected = ref(false);
const keyword = ref("");
const selectedCategory = ref("all");
const selectedDate = ref("");
const selectedVersion = ref(null);
const recordDialog = ref(false);
const detailDialog = ref(false);
const editingItem = ref(null);
const detailItem = ref(null);
const importFile = ref(null);

function getLocalDateString(date = new Date()) {
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, "0");
  const day = String(date.getDate()).padStart(2, "0");
  return `${year}-${month}-${day}`;
}
const today = getLocalDateString();

const emptyForm = () => ({
  title: "",
  date: getLocalDateString(),
  version: "Protel 98",
  category: "Protel 98",
  status: "進行中",
  difficulty: "中等",
  project: "",
  purpose: "",
  steps: [""],
  parameters: "",
  photos: [""],
  troubleshooting: "",
  note: "",
});
const form = ref(emptyForm());

function parsePhotoLinks(value) {
  const entries = Array.isArray(value)
    ? value
    : String(value || "").split(/[\n,;]+/);
  return [...new Set(entries.map(v => String(v).trim()).filter(url => {
    try {
      const parsed = new URL(url);
      return parsed.protocol === "https:" || parsed.protocol === "http:";
    } catch {
      return false;
    }
  }))];
}

const photoLinksPreview = computed(() => parsePhotoLinks(form.value.photos));
function addPhotoInput() { form.value.photos.push(""); }
function removePhotoInput(index) {
  if (form.value.photos.length > 1) form.value.photos.splice(index, 1);
}
function addStep() { form.value.steps.push(""); }
function removeStep(index) {
  if (form.value.steps.length > 1) form.value.steps.splice(index, 1);
}

const todayCount = computed(() =>
  items.value.filter(item => item.date === today).length
);
const pendingCount = computed(() =>
  items.value.filter(item => ["待整理", "需驗證"].includes(item.status)).length
);
const completedCount = computed(() =>
  items.value.filter(item => item.status === "已完成").length
);

const filteredItems = computed(() => {
  const search = keyword.value.trim().toLocaleLowerCase();
  return items.value
    .filter(item => {
      const categoryMatched = selectedCategory.value === "all" ||
        item.category === selectedCategory.value;
      const dateMatched = !selectedDate.value || item.date === selectedDate.value;
      const versionMatched = !selectedVersion.value || item.version === selectedVersion.value;
      const searchable = [
        item.title, item.version, item.category, item.status, item.difficulty,
        item.project, item.purpose, item.steps.join(" "), item.parameters,
        item.troubleshooting, item.note,
      ].join(" ").toLocaleLowerCase();
      return categoryMatched && dateMatched && versionMatched &&
        (!search || searchable.includes(search));
    })
    .sort((a, b) => {
      const dateCompare = String(b.date || "").localeCompare(String(a.date || ""));
      if (dateCompare !== 0) return dateCompare;
      return Number(b.updatedAt || b.createdAt || 0) -
        Number(a.updatedAt || a.createdAt || 0);
    });
});

let unsubscribeItems = null;

function normalizeItem(raw, key) {
  const rawSteps = Array.isArray(raw?.steps)
    ? raw.steps
    : String(raw?.steps || "").split(/\r?\n/);
  return {
    id: String(raw?.id || key || ""),
    title: String(raw?.title ?? ""),
    date: String(raw?.date ?? ""),
    version: String(raw?.version ?? "Protel 98"),
    category: String(raw?.category ?? "其他"),
    status: String(raw?.status ?? "待整理"),
    difficulty: String(raw?.difficulty ?? "中等"),
    project: String(raw?.project ?? ""),
    purpose: String(raw?.purpose ?? ""),
    steps: rawSteps.map(v => String(v).trim()).filter(Boolean),
    parameters: String(raw?.parameters ?? ""),
    photos: parsePhotoLinks(raw?.photos ?? raw?.photoUrls ?? []),
    troubleshooting: String(raw?.troubleshooting ?? ""),
    note: String(raw?.note ?? ""),
    createdAt: Number(raw?.createdAt) || 0,
    updatedAt: Number(raw?.updatedAt) || 0,
  };
}

function categoryColor(category) {
  const colors = {
    "Protel 98": "indigo", "Protel 99 SE": "blue",
    "PCB Layout": "teal", "PAD / VIA": "deep-purple",
    Polygon: "cyan-9", "NET / GND": "green",
    DRC: "orange", Layer: "blue-grey", Gerber: "brown",
    Shortcut: "purple", Troubleshooting: "deep-orange",
    "PCIe / M.2": "pink", 其他: "grey-7",
  };
  return colors[category] || "grey";
}
function statusColor(status) {
  const colors = {
    待整理: "grey-7", 進行中: "orange",
    已完成: "positive", 需驗證: "deep-orange", 暫停: "blue-grey",
  };
  return colors[status] || "grey";
}

function loadItems() {
  loading.value = true;
  connected.value = false;
  if (unsubscribeItems) {
    unsubscribeItems();
    unsubscribeItems = null;
  }

  unsubscribeItems = onValue(
    dbRef(db, FIREBASE_PATH),
    snapshot => {
      try {
        const data = snapshot.val();
        if (!data) {
          items.value = [];
        } else {
          const entries = Array.isArray(data)
            ? data.map((value, index) => [String(index), value])
            : Object.entries(data);
          items.value = entries
            .map(([key, value]) => normalizeItem(value, key))
            .filter(item => item.title)
            .sort((a, b) => String(b.date).localeCompare(String(a.date)));
        }
        connected.value = true;
        loading.value = false;
      } catch (error) {
        console.error(error);
        loading.value = false;
        connected.value = false;
        $q.notify({ type: "negative", message: `讀取手冊失敗：${error.message}` });
      }
    },
    error => {
      console.error(error);
      loading.value = false;
      connected.value = false;
      $q.notify({ type: "negative", message: `Firebase 連線失敗：${error.message}` });
    }
  );
}

function openAddDialog() {
  editingItem.value = null;
  form.value = emptyForm();
  recordDialog.value = true;
}
function openEditDialog(item) {
  if (!item) return;
  editingItem.value = item;
  form.value = {
    title: item.title,
    date: item.date || getLocalDateString(),
    version: item.version || "Protel 98",
    category: item.category || "其他",
    status: item.status || "待整理",
    difficulty: item.difficulty || "中等",
    project: item.project,
    purpose: item.purpose,
    steps: item.steps.length ? [...item.steps] : [""],
    parameters: item.parameters,
    photos: item.photos.length ? [...item.photos] : [""],
    troubleshooting: item.troubleshooting,
    note: item.note,
  };
  recordDialog.value = true;
}
function openDetailDialog(item) {
  detailItem.value = item;
  detailDialog.value = true;
}

async function saveItem() {
  const title = form.value.title.trim();
  if (!title || saving.value) return;

  const isEditing = Boolean(editingItem.value);
  const id = isEditing
    ? editingItem.value.id
    : `manual-${Date.now()}-${Math.random().toString(36).slice(2, 8)}`;
  const now = Date.now();

  const itemData = {
    id,
    title,
    date: form.value.date || getLocalDateString(),
    version: form.value.version || "通用",
    category: form.value.category || "其他",
    status: form.value.status || "待整理",
    difficulty: form.value.difficulty || "中等",
    project: form.value.project.trim(),
    purpose: form.value.purpose.trim(),
    steps: form.value.steps.map(v => String(v).trim()).filter(Boolean),
    parameters: form.value.parameters.trim(),
    photos: parsePhotoLinks(form.value.photos),
    troubleshooting: form.value.troubleshooting.trim(),
    note: form.value.note.trim(),
    createdAt: isEditing ? Number(editingItem.value.createdAt) || now : now,
    updatedAt: now,
  };

  saving.value = true;
  try {
    await set(dbRef(db, `${FIREBASE_PATH}/${id}`), itemData);
    recordDialog.value = false;
    $q.notify({
      type: "positive",
      message: isEditing ? "操作手冊已更新並同步 Firebase。" : "操作手冊已新增並同步 Firebase。",
    });
  } catch (error) {
    console.error(error);
    $q.notify({ type: "negative", message: `儲存手冊失敗：${error.message}` });
  } finally {
    saving.value = false;
  }
}

function deleteItem(item) {
  $q.dialog({
    title: "確認刪除操作手冊",
    message: `確定要刪除「${item.title}」嗎？此操作會同步刪除 Firebase 資料。`,
    cancel: { label: "取消", flat: true },
    ok: { label: "刪除", color: "negative", unelevated: true },
    persistent: true,
  }).onOk(async () => {
    if (saving.value) return;
    saving.value = true;
    try {
      await remove(dbRef(db, `${FIREBASE_PATH}/${item.id}`));
      $q.notify({ type: "positive", message: `已刪除「${item.title}」。` });
    } catch (error) {
      console.error(error);
      $q.notify({ type: "negative", message: `刪除手冊失敗：${error.message}` });
    } finally {
      saving.value = false;
    }
  });
}

async function handleImportFile(file) {
  if (!file) return;
  try {
    const parsed = JSON.parse(await file.text());
    if (!Array.isArray(parsed)) throw new Error("JSON 最外層格式必須是陣列。");

    const payload = {};
    parsed.forEach((raw, index) => {
      const item = normalizeItem(raw, `manual-import-${index + 1}`);
      if (!item.title) return;
      let id = item.id || `manual-import-${index + 1}`;
      if (payload[id]) id = `${id}-${index + 1}`;
      payload[id] = {
        ...item,
        id,
        date: item.date || getLocalDateString(),
        updatedAt: Date.now(),
      };
    });
    if (!Object.keys(payload).length) throw new Error("JSON 中沒有可匯入的手冊資料。");

    $q.dialog({
      title: "確認匯入 JSON",
      message: `即將匯入 ${Object.keys(payload).length} 筆手冊，並完整覆蓋 Firebase 路徑「${FIREBASE_PATH}」目前的內容。請先匯出備份。`,
      cancel: { label: "取消", flat: true },
      ok: { label: "確認覆蓋並同步", color: "negative", unelevated: true },
      persistent: true,
    }).onOk(async () => {
      if (saving.value) return;
      saving.value = true;
      try {
        await set(dbRef(db, FIREBASE_PATH), payload);
        $q.notify({ type: "positive", message: `已匯入 ${Object.keys(payload).length} 筆手冊。` });
      } catch (error) {
        console.error(error);
        $q.notify({ type: "negative", message: `匯入 Firebase 失敗：${error.message}` });
      } finally {
        saving.value = false;
        importFile.value = null;
      }
    }).onCancel(() => { importFile.value = null; });
  } catch (error) {
    console.error(error);
    importFile.value = null;
    $q.notify({ type: "negative", message: `JSON 讀取失敗：${error.message}` });
  }
}

function exportJson() {
  const exportData = items.value.map(item => ({
    id: item.id,
    title: item.title,
    date: item.date,
    version: item.version,
    category: item.category,
    status: item.status,
    difficulty: item.difficulty,
    project: item.project,
    purpose: item.purpose,
    steps: item.steps,
    parameters: item.parameters,
    photos: item.photos,
    troubleshooting: item.troubleshooting,
    note: item.note,
    createdAt: item.createdAt,
    updatedAt: item.updatedAt,
  }));
  const blob = new Blob([JSON.stringify(exportData, null, 2)], {
    type: "application/json;charset=utf-8",
  });
  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");
  link.href = url;
  link.download = "protel-manual-records.json";
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  URL.revokeObjectURL(url);
  $q.notify({ type: "positive", message: `已匯出 ${exportData.length} 筆操作手冊。` });
}

onMounted(loadItems);
onUnmounted(() => {
  if (unsubscribeItems) unsubscribeItems();
});
</script>

<style scoped>
.preserve-lines {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
</style>
