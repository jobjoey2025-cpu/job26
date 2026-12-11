<template>
  <q-page class="bg-grey-2 q-pa-md">
    <div class="page-container">

      <!-- Header -->
      <div class="row items-center justify-between q-mb-lg">
        <div>
          <div class="text-h5 text-weight-bold">
            67G 04144 面板製作樣品
          </div>
          <div class="text-caption text-grey-7 q-mt-xs">
            Panel Sample Manufacturing Management
          </div>
        </div>
        <div class="row q-gutter-sm">
          <q-btn outline color="primary" icon="print" label="列印" @click="printPage" />
          <q-btn color="primary" icon="file_download" label="匯出 JSON" @click="exportJSON" />
        </div>
      </div>

      <!-- Project overview -->
      <q-card flat bordered class="q-mb-md">
        <q-card-section>
          <div class="row items-center justify-between">
            <div class="text-h6 text-weight-bold">
              專案基本資料
            </div>
            <q-badge color="positive" label="Prj B 優先執行" />
          </div>

          <div class="row q-col-gutter-md q-mt-sm">
            <div v-for="item in overview" :key="item.label" class="col-12 col-sm-6 col-md-3">
              <div class="text-caption text-grey-7">
                {{ item.label }}
              </div>
              <div class="text-subtitle1 text-weight-medium">
                {{ item.value }}
              </div>
            </div>
          </div>
        </q-card-section>
      </q-card>

      <!-- Project A / B -->
      <div class="text-h6 text-weight-bold q-mb-md">
        製作方案比較
      </div>

      <div class="row q-col-gutter-md q-mb-lg">
        <div v-for="project in projects" :key="project.id" class="col-12 col-md-6">
          <q-card flat bordered class="full-height" :class="project.id === 'B' ? 'active-project' : ''">
            <q-img :src="project.image" height="190px" fit="contain" class="bg-grey-1" />
            <q-card-section>
              <div class="row items-center justify-between">
                <div class="text-h6 text-weight-bold">
                  {{ project.title }}
                </div>
                <q-badge :color="project.id === 'B' ? 'positive' : 'grey-7'">
                  {{ project.status }}
                </q-badge>
              </div>

              <div class="text-caption text-grey-7 q-mb-md">
                {{ project.description }}
              </div>

              <q-list dense separator>
                <q-item v-for="feature in project.features" :key="feature">
                  <q-item-section avatar>
                    <q-icon name="check_circle" color="primary" size="18px" />
                  </q-item-section>
                  <q-item-section>{{ feature }}</q-item-section>
                </q-item>
              </q-list>
            </q-card-section>
          </q-card>
        </div>
      </div>

      <!-- Prj B specifications -->
      <q-card flat bordered class="q-mb-lg">
        <q-card-section>
          <div class="text-h6 text-weight-bold">
            Prj B｜雷射雕刻加工規格
          </div>
          <div class="text-caption text-grey-7">
            Laser Engraving Specification
          </div>
        </q-card-section>

        <q-separator />

        <q-card-section>
          <div class="row q-col-gutter-md">
            <div v-for="item in specifications" :key="item.label" class="col-6 col-md-3">
              <div class="spec-box">
                <div class="text-caption text-grey-7">
                  {{ item.label }}
                </div>
                <div class="text-subtitle1 text-weight-bold">
                  {{ item.value }}
                </div>
              </div>
            </div>
          </div>

          <q-banner class="bg-blue-1 text-blue-10 q-mt-md rounded-borders">
            <template v-slot:avatar>
              <q-icon name="info" />
            </template>
            PDF 圖檔中白色字體為需要雷射雕刻的部分。
            加工前請確認文字、商標、位置及雕刻顯色效果。
          </q-banner>
        </q-card-section>
      </q-card>

      <!-- Laser reference images -->
      <q-card flat bordered class="q-mb-lg">
        <q-card-section>
          <div class="text-h6 text-weight-bold">
            雷射雕刻與材質參考
          </div>
        </q-card-section>

        <q-card-section>
          <div class="row q-col-gutter-md">
            <div v-for="(img, index) in referenceImages" :key="index" class="col-12 col-sm-6">
              <q-img :src="img.url" :ratio="1.5" fit="contain" class="bg-grey-1 rounded-borders"
                @click="openImage(img.url)" style="cursor:pointer" />
              <div class="text-caption text-grey-7 q-mt-xs">
                {{ img.title }}
              </div>
            </div>
          </div>
        </q-card-section>
      </q-card>

      <!-- Quotation -->
      <q-card flat bordered class="q-mb-lg">
        <q-card-section>
          <div class="text-h6 text-weight-bold">
            雷射雕刻報價紀錄
          </div>
        </q-card-section>

        <q-card-section>
          <div class="row items-center q-col-gutter-md">
            <div class="col-12 col-md-5">
              <div class="text-caption text-grey-7">
                雷翊科技有限公司
              </div>
              <div class="text-h3 text-positive text-weight-bold">
                NT$ 1,050
              </div>
              <div class="text-caption text-grey-7">
                1 片／含稅
              </div>
            </div>

            <div class="col-12 col-md-7">
              <q-markup-table flat bordered>
                <tbody>
                  <tr>
                    <td>加工數量</td>
                    <td class="text-weight-bold">1 片</td>
                  </tr>
                  <tr>
                    <td>報價金額</td>
                    <td>NT$ 1,050</td>
                  </tr>
                  <tr>
                    <td>稅金</td>
                    <td>含稅</td>
                  </tr>
                  <tr>
                    <td>基本費</td>
                    <td>1 小時基本費</td>
                  </tr>
                </tbody>
              </q-markup-table>
            </div>
          </div>

          <q-banner class="bg-orange-1 text-orange-10 q-mt-md rounded-borders">
            <template v-slot:avatar>
              <q-icon name="warning" />
            </template>
            待確認：1,050 元是否已包含原報價單的改字費用，
            避免重複計價。
          </q-banner>
        </q-card-section>
      </q-card>

      <!-- Vendors -->
      <div class="text-h6 text-weight-bold q-mb-md">
        供應商資料
      </div>

      <div class="row q-col-gutter-md q-mb-lg">
        <div v-for="vendor in vendors" :key="vendor.name" class="col-12 col-md-6">
          <q-card flat bordered class="full-height">
            <q-card-section>
              <div class="row items-center justify-between">
                <div class="text-subtitle1 text-weight-bold">
                  {{ vendor.name }}
                </div>
                <q-badge v-if="vendor.status" color="positive">
                  {{ vendor.status }}
                </q-badge>
              </div>

              <q-separator class="q-my-sm" />

              <div v-for="contact in vendor.contacts" :key="contact.label" class="row q-py-xs">
                <div class="col-4 text-grey-7 text-caption">
                  {{ contact.label }}
                </div>
                <div class="col-8 text-body2">
                  {{ contact.value }}
                </div>
              </div>

              <div v-if="vendor.website" class="q-mt-sm">
                <q-btn flat dense color="primary" icon="language" label="官方網站" :href="vendor.website" target="_blank" />
              </div>
            </q-card-section>
          </q-card>
        </div>
      </div>

      <!-- Brand references -->
      <!-- <q-card flat bordered class="q-mb-lg">
        <q-card-section>
          <div class="text-h6 text-weight-bold">
            零件品牌標誌參考
          </div>
        </q-card-section>

        <q-list separator>
          <q-item v-for="brand in brands" :key="brand.name" clickable tag="a" :href="brand.url" target="_blank">
            <q-item-section avatar>
              <q-icon name="business" color="primary" />
            </q-item-section>
            <q-item-section>
              <q-item-label class="text-weight-medium">
                {{ brand.name }}
              </q-item-label>
              <q-item-label caption>
                {{ brand.url }}
              </q-item-label>
            </q-item-section>
            <q-item-section side>
              <q-icon name="open_in_new" />
            </q-item-section>
          </q-item>
        </q-list>
      </q-card> -->

      <!-- Brand references -->
      <q-card flat bordered class="q-mb-lg">
        <q-card-section>
          <div class="text-h6 text-weight-bold">
            零件品牌標誌參考
          </div>
          <div class="text-caption text-grey-7">
            Brand Logo Reference
          </div>
        </q-card-section>

        <q-separator />

        <q-list separator>
          <q-item v-for="brand in brands" :key="brand.name" clickable tag="a" :href="brand.url" target="_blank"
            class="q-py-md">
            <!-- Logo Image -->
            <q-item-section avatar>
              <div class="brand-logo-box">
                <q-img v-if="brand.image" :src="brand.image" fit="contain" width="100%" height="100%" />
                <q-icon v-else name="business" color="grey-6" size="36px" />
              </div>
            </q-item-section>

            <!-- Brand Information -->
            <q-item-section>
              <q-item-label class="text-subtitle1 text-weight-bold">
                {{ brand.name }}
              </q-item-label>

              <q-item-label caption>
                {{ brand.description }}
              </q-item-label>

              <q-item-label caption class="text-primary">
                {{ brand.url }}
              </q-item-label>
            </q-item-section>

            <!-- External Link -->
            <q-item-section side>
              <q-icon name="open_in_new" color="grey-7" />
            </q-item-section>
          </q-item>
        </q-list>
      </q-card>

      <!-- CAD / PDF files -->
      <q-card flat bordered class="q-mb-lg">
        <q-card-section>
          <div class="text-h6 text-weight-bold">
            圖面與參考資料
          </div>
          <div class="text-caption text-grey-7">
            CAD / PDF / 3D Reference
          </div>
        </q-card-section>

        <q-markup-table flat separator="horizontal">
          <thead>
            <tr>
              <th class="text-left">資料名稱</th>
              <th class="text-left">格式</th>
              <th class="text-left">用途</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="file in files" :key="file.name">
              <td>{{ file.name }}</td>
              <td>
                <q-badge color="blue-grey">
                  {{ file.format }}
                </q-badge>
              </td>
              <td>{{ file.description }}</td>
            </tr>
          </tbody>
        </q-markup-table>

        <q-card-section>
          <div class="text-caption text-grey-7">
            注意：此處為圖檔清單紀錄，尚未附加實際 DWG / PDF 檔案。
          </div>
        </q-card-section>
      </q-card>

      <!-- Prj A dimensions -->
      <q-card flat bordered class="q-mb-lg">
        <q-card-section>
          <div class="text-h6 text-weight-bold">
            Prj A｜面板尺寸修改紀錄
          </div>
          <div class="text-caption text-grey-7">
            Structural Modification
          </div>
        </q-card-section>

        <q-card-section>
          <div class="row q-col-gutter-md">
            <div v-for="item in dimensions" :key="item.label" class="col-6 col-md-3">
              <div class="spec-box">
                <div class="text-caption text-grey-7">
                  {{ item.label }}
                </div>
                <div class="text-h6 text-primary text-weight-bold">
                  {{ item.value }}
                </div>
              </div>
            </div>
          </div>

          <q-list separator class="q-mt-md">
            <q-item v-for="item in modificationNotes" :key="item">
              <q-item-section avatar>
                <q-icon name="build" color="primary" />
              </q-item-section>
              <q-item-section>{{ item }}</q-item-section>
            </q-item>
          </q-list>
        </q-card-section>
      </q-card>

      <!-- Manufacturing checklist -->
      <!-- <q-card flat bordered class="q-mb-lg">
        <q-card-section>
          <div class="row items-center justify-between">
            <div>
              <div class="text-h6 text-weight-bold">
                Prj B｜製作進度追蹤
              </div>
              <div class="text-caption text-grey-7">
                Manufacturing Checklist
              </div>
            </div>
            <q-badge color="primary">
              {{ completedCount }} / {{ tasks.length }} 完成
            </q-badge>
          </div>

          <q-linear-progress :value="progress" color="positive" size="10px" rounded class="q-mt-md" />

          <div class="text-caption text-grey-7 q-mt-xs">
            完成率 {{ Math.round(progress * 100) }}%
          </div>
        </q-card-section>

        <q-separator />

        <q-card-section>
          <q-list separator>
            <q-item v-for="task in tasks" :key="task.id">
              <q-item-section avatar>
                <q-checkbox v-model="task.done" color="positive" />
              </q-item-section>
              <q-item-section>
                <q-item-label :class="task.done ? 'text-grey-6' : 'text-weight-medium'">
                  {{ task.title }}
                </q-item-label>
              </q-item-section>
              <q-item-section side>
                <q-badge :color="task.done ? 'positive' : 'grey-6'">
                  {{ task.done ? '完成' : '待處理' }}
                </q-badge>
              </q-item-section>
            </q-item>
          </q-list>
        </q-card-section>
      </q-card> -->

      <!-- Conclusion -->
      <q-card flat bordered class="bg-blue-grey-10 text-white q-mb-lg">
        <q-card-section>
          <div class="text-h6 text-weight-bold">
            專案執行結論
          </div>
          <q-separator dark class="q-my-md" />
          <div class="text-body1">
            目前優先採用 Prj B 原面板方案，
            沿用既有設計與報價，增加文字雷射雕刻加工。
          </div>
          <q-list dark dense class="q-mt-sm">
            <q-item v-for="(item, index) in conclusions" :key="index">
              <q-item-section avatar>
                <q-icon name="check_circle" color="light-green-4" />
              </q-item-section>
              <q-item-section>{{ item }}</q-item-section>
            </q-item>
          </q-list>
        </q-card-section>
      </q-card>

      <div class="text-center text-caption text-grey-6 q-py-md">
        67G 04144 Panel Sample Management
      </div>

    </div>
  </q-page>
</template>

<script setup>
import { computed, reactive } from 'vue'
import { useQuasar } from 'quasar'

const $q = useQuasar()

// 專案基本資料
const overview = [
  { label: '專案名稱', value: '67G 04144 面板' },
  { label: '目前方案', value: 'Prj B 原面板方案' },
  { label: '樣品數量', value: '1 片' },
  { label: '預計交貨', value: '1 月' },
  { label: '面板尺寸', value: '427.5 × 351.5 mm' },
  { label: '主要加工', value: '雷射雕刻' },
  { label: '材料', value: '鋁 T6' },
  { label: '表面處理', value: '烤漆' }
]

// 方案比較
const projects = [
  {
    id: 'A',
    title: 'Prj A',
    status: '備用方案',
    description: '面板結構修改及外觀調整',
    image: 'https://lh3.googleusercontent.com/d/1O1Gas6dnhnh5dxGudu5zTVXgoniRwHvf=w1200',
    features: [
      '表面材質：鋁色陽極處理',
      '保留原有孔位',
      '增加左右對稱把手',
      '上方增加 15 mm',
      '下方增加 10 mm',
      '左右對稱增加，總長 485 mm'
    ]
  },
  {
    id: 'B',
    title: 'Prj B',
    status: '優先執行',
    description: '沿用原面板，增加文字雷射雕刻',
    image: 'https://lh3.googleusercontent.com/d/1Ta01lk0TVsO5b2Fawpi04gXUVHHr_5Ep=w1200',
    features: [
      '原本方案先 GO',
      '沿用原報價單並增加改字',
      '材料：鋁 T6',
      '表面處理：烤漆',
      '尺寸：427.5 × 351.5 mm',
      '數量：1 片'
    ]
  }
]

// Prj B 規格
const specifications = [
  { label: '加工方式', value: '雷射雕刻' },
  { label: '材料', value: '鋁 T6' },
  { label: '表面處理', value: '烤漆' },
  { label: '數量', value: '1 片' },
  { label: '長度', value: '427.5 mm' },
  { label: '寬度', value: '351.5 mm' },
  { label: '雕刻內容', value: 'PDF 白色文字' },
  { label: '參考圖面', value: 'GSW-04144-67R1-G6.pdf' }
]

// 參考圖片
const referenceImages = [
  {
    title: '雷射雕刻畫面 1',
    url: 'https://lh3.googleusercontent.com/d/1Ta01lk0TVsO5b2Fawpi04gXUVHHr_5Ep=w1200'
  },
  {
    title: '雷射雕刻畫面 2',
    url: 'https://lh3.googleusercontent.com/d/16kdwh_1x3hFgMgmQQMj1OUVwnIVElpjP=w1200'
  },
  {
    title: '鋁材質參考 1',
    url: 'https://lh3.googleusercontent.com/d/1dMwvafQ89BPhV3Fvj9rvhI-pPgK7VNX9=w1200'
  },
  {
    title: '鋁材質參考 2',
    url: 'https://lh3.googleusercontent.com/d/1hENl7cjbNNBlM8tEpa-fjVjY6JZGLgA-=w1200'
  }
]

// 供應商
const vendors = [
  {
    name: '雷翊科技有限公司',
    status: '已取得報價',
    contacts: [
      { label: '聯絡人', value: '林明政' },
      { label: '手機', value: '0932-205-745' },
      { label: '電話', value: '03-350-2227' },
      { label: '傳真', value: '03-350-9527' },
      { label: '地址', value: '桃園市龜山區紅寶一街18號1樓' },
      { label: '統編', value: '28535146' },
      { label: 'Email', value: 'lae.leo@msa.hinet.net' }
    ]
  },
  // {
  //   name: '展群',
  //   contacts: [
  //     { label: '聯絡人', value: '朱秉豐' },
  //     { label: '手機', value: '0905-313-887' }
  //   ]
  // },
  // {
  //   name: '翔達',
  //   contacts: [
  //     { label: '聯絡人', value: '溫先生' },
  //     { label: '加工項目', value: '鈑金加工' },
  //     { label: '備註', value: '具 CNC 加工能力，但 CNC 為外包' }
  //   ]
  // },
  // {
  //   name: '展創科技模型',
  //   website: 'https://www.maxmodel.com.tw/',
  //   contacts: [
  //     { label: '電話', value: '+886-2-2950-4488' },
  //     { label: 'Email', value: 'service@maxmodel.com.tw' },
  //     { label: '服務', value: '模型製作' }
  //   ]
  // }
]

// 品牌
// const brands = [
//   {
//     name: 'Radiall',
//     url: 'https://www.radiall.com/'
//   },
//   {
//     name: 'Keysight',
//     url: 'https://www.keysight.com/tw/zh/home.html'
//   },
//   {
//     name: '西科',
//     url: 'https://www.szxike.com/en/waveguide-switch'
//   }
// ]
const brands = [
  {
    name: 'Radiall',
    description: 'RF Connector / Microwave Components',
    url: 'https://www.radiall.com/',
    image: 'https://lh3.googleusercontent.com/d/1XMCHMghJW0qYFeoNpE6SrYUxM9vWU-Q8=w1200'
  },
  {
    name: 'Keysight',
    description: 'Test & Measurement Equipment',
    url: 'https://www.keysight.com/tw/zh/home.html',
    image: 'https://lh3.googleusercontent.com/d/1-QDIZQfGTc5DYTJns0OC68nAnOwe14oc=w1200'
  },
  {
    name: '西科',
    description: 'Waveguide Switch',
    url: 'https://www.szxike.com/en/waveguide-switch',
    image: 'https://lh3.googleusercontent.com/d/1OPa3j4lMrMqbC1L2lIxZTFC-I6mFA5oT=w1200'
  }
]


// 圖面資料
const files = [
  {
    name: 'G115-0325-01B(GSW_04144_面板_8U_PC版)',
    format: 'DWG',
    description: '有尺寸 CAD 圖'
  },
  {
    name: 'GSW_04144_面板',
    format: 'DWG',
    description: '原始面板圖'
  },
  {
    name: 'GSW-04144-67R1-G6',
    format: 'PDF',
    description: '雷射雕刻文字依據'
  },
  {
    name: '3D Wolf',
    format: '3D',
    description: '外觀模型參考'
  }
]

// Prj A 尺寸
const dimensions = [
  { label: '上方增加', value: '+15 mm' },
  { label: '下方增加', value: '+10 mm' },
  { label: '左右延伸', value: '對稱增加' },
  { label: '總長', value: '485 mm' }
]

const modificationNotes = [
  '保留原有孔位',
  '增加左右對稱把手',
  '表面材質採用鋁色陽極處理',
  '鈑金及 CNC 加工需求'
]

// 製作進度
const tasks = reactive([
  { id: 1, title: '確認 Prj B 原始面板圖面版本', done: false },
  { id: 2, title: '確認 PDF 白色文字與雷射雕刻範圍', done: false },
  { id: 3, title: '確認鋁 T6 材料與烤漆顏色', done: false },
  { id: 4, title: '確認雷射雕刻後文字顯色效果', done: false },
  { id: 5, title: '確認雷翊科技 1,050 元含稅報價', done: false },
  { id: 6, title: '確認是否包含原報價單改字費用', done: false },
  { id: 7, title: '確認 1 月交貨日期', done: false },
  { id: 8, title: '完成樣品加工與外觀驗收', done: false }
])

const completedCount = computed(() =>
  tasks.filter(task => task.done).length
)

const progress = computed(() =>
  tasks.length ? completedCount.value / tasks.length : 0
)

const conclusions = [
  '沿用既有面板設計',
  '採用鋁 T6、烤漆表面',
  '依照 PDF 白色文字進行雷射雕刻',
  '雷翊科技目前報價 1,050 元（含稅）',
  '目標 1 月交貨',
  'Prj A 結構修改保留為後續方案'
]

// 開啟參考圖片
function openImage(url) {
  window.open(url, '_blank')
}

// 列印
function printPage() {
  window.print()
}

// 匯出 JSON
function exportJSON() {
  const data = {
    project: '67G 04144 面板',
    selectedProject: 'Prj B',
    overview,
    projects,
    specifications,
    vendors,
    brands,
    files,
    dimensions,
    tasks: tasks.map(task => ({ ...task })),
    progress: {
      completed: completedCount.value,
      total: tasks.length,
      percentage: Math.round(progress.value * 100)
    },
    quotation: {
      vendor: '雷翊科技有限公司',
      quantity: 1,
      price: 1050,
      taxIncluded: true
    }
  }

  const blob = new Blob(
    [JSON.stringify(data, null, 2)],
    { type: 'application/json;charset=utf-8' }
  )

  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')

  link.href = url
  link.download = '67G_04144_Panel_Sample.json'
  link.click()

  URL.revokeObjectURL(url)

  $q.notify({
    type: 'positive',
    message: 'JSON 匯出完成'
  })
}
</script>

<style scoped>
.page-container {
  max-width: 1280px;
  margin: 0 auto;
}

.active-project {
  border: 2px solid #21ba45;
}

.spec-box {
  height: 100%;
  min-height: 76px;
  padding: 12px;
  border-radius: 8px;
  background: #f3f5f7;
}

@media print {
  .page-container {
    max-width: 100%;
  }

  .q-btn {
    display: none !important;
  }

  .q-card {
    break-inside: avoid;
    box-shadow: none !important;
  }

  body {
    background: white !important;
  }
}

/* ------ */
.brand-logo-box {
  width: 100px;
  height: 70px;
  padding: 5px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
}

.brand-logo-box img {
  object-fit: contain;
}

@media (max-width: 600px) {
  .brand-logo-box {
    width: 75px;
    height: 60px;
  }
}


</style>
