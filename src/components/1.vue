<template>
  <q-page class="bg-grey-2">

    <!-- Header -->
    <div class="hero-section text-white">
      <div class="container q-py-xl">
        <div class="row items-center justify-between">
          <div>
            <div class="text-overline text-blue-3">
              PANEL DESIGN & MANUFACTURING REVIEW
            </div>
            <div class="text-h3 text-weight-bold">
              67G 04144
            </div>
            <div class="text-h5 q-mt-sm">
              面板印刷與加工評估
            </div>
            <div class="text-body2 text-blue-grey-3 q-mt-md">
              外觀設計 ・ 印刷製程 ・ CNC 加工 ・ 機構配置
            </div>
          </div>
          <q-icon name="precision_manufacturing" size="76px" color="blue-3" class="gt-xs" />
        </div>

        <div class="row q-col-gutter-sm q-mt-lg">
          <div class="col-auto">
            <q-chip color="blue-8" text-color="white">
              Design Review
            </q-chip>
          </div>
          <div class="col-auto">
            <q-chip color="blue-8" text-color="white">
              Version 01
            </q-chip>
          </div>
          <div class="col-auto">
            <q-chip color="blue-8" text-color="white">
              Preliminary Evaluation
            </q-chip>
          </div>
        </div>
      </div>
    </div>

    <div class="container q-py-lg">

      <!-- Executive Summary -->
      <q-card flat bordered class="q-mb-lg">
        <q-card-section>
          <div class="section-title">
            <q-icon name="summarize" color="primary" size="25px" />
            評估摘要
          </div>
          <p class="text-body1 q-mb-md">
            本次以現有 67G 04144 面板設計為基礎，
            評估外觀配置、文字印刷、彩色 ICON、鋁板表面處理、
            把手位置及 CNC 加工尺寸。
          </p>

          <div class="row q-col-gutter-md">
            <div class="col-6 col-md-3" v-for="item in summary" :key="item.title">
              <q-card flat class="summary-card">
                <q-card-section>
                  <q-icon :name="item.icon" size="28px" color="primary" />
                  <div class="text-subtitle2 text-weight-bold q-mt-sm">
                    {{ item.title }}
                  </div>
                  <div class="text-caption text-grey-7">
                    {{ item.value }}
                  </div>
                </q-card-section>
              </q-card>
            </div>
          </div>
        </q-card-section>
      </q-card>

      <!-- 01 Overall Design -->
      <section id="design" class="q-mb-xl">
        <div class="section-title">
          <span class="section-number">01</span>
          面板整體設計
        </div>

        <q-card flat bordered>
          <q-img :src="images.overall" fit="contain" class="design-image" :ratio="16 / 9" />
          <q-card-section>
            <div class="text-h6 text-weight-bold">
              67G 04144 面板外觀配置
            </div>
            <p class="text-grey-7 q-mb-sm">
              保留現有主要設計，以 4 × 7 測試區域為主體，
              搭配品牌識別、產品名稱及功能說明。
            </p>
            <q-list dense>
              <q-item>
                <q-item-section avatar>
                  <q-icon name="check_circle" color="positive" />
                </q-item-section>
                <q-item-section>測試區域排列規則、整體對稱。</q-item-section>
              </q-item>
              <q-item>
                <q-item-section avatar>
                  <q-icon name="check_circle" color="positive" />
                </q-item-section>
                <q-item-section>保留左右把手及固定空間。</q-item-section>
              </q-item>
              <q-item>
                <q-item-section avatar>
                  <q-icon name="check_circle" color="positive" />
                </q-item-section>
                <q-item-section>優先調整文字層級及 ICON 位置。</q-item-section>
              </q-item>
            </q-list>
          </q-card-section>
        </q-card>
      </section>

      <!-- 02 Printing -->
      <section id="printing" class="q-mb-xl">
        <div class="section-title">
          <span class="section-number">02</span>
          文字與印刷加工方式
        </div>

        <div class="row q-col-gutter-md">
          <div class="col-12 col-md-6">
            <q-card flat bordered class="full-height">
              <q-card-section>
                <div class="text-h6">一般文字標示</div>
                <q-badge color="blue-grey">雷射雕刻</q-badge>
                <p class="text-grey-7 q-mt-md">
                  適合一般規格文字、產品名稱及功能標示。
                  具備加工簡潔、耐久等優點。
                </p>
              </q-card-section>
            </q-card>
          </div>

          <div class="col-12 col-md-6">
            <q-card flat bordered class="full-height">
              <q-card-section>
                <div class="text-h6">彩色文字</div>
                <q-badge color="primary">蝕刻填墨</q-badge>
                <p class="text-grey-7 q-mt-md">
                  優先評估展群精密的蝕刻填墨方式，
                  確認色彩、字體及細節呈現能力。
                </p>
              </q-card-section>
            </q-card>
          </div>

          <div class="col-12">
            <q-card flat bordered>
              <q-card-section>
                <div class="row items-center q-col-gutter-md">
                  <div class="col-12 col-md-5">
                    <q-img :src="images.iconSample" fit="contain" :ratio="5 / 4" />
                  </div>
                  <div class="col-12 col-md-7">
                    <div class="text-h6">ICON 圖示</div>
                    <q-badge color="positive">
                      建議採用彩色銘版
                    </q-badge>
                    <p class="text-grey-7 q-mt-md">
                      考量漸層、色彩及小尺寸圖示的呈現效果，
                      建議採用銘版方式製作。
                    </p>
                    <div class="text-subtitle2">
                      提供廠商 SVG 彩色向量圖
                    </div>
                    <q-img :src="images.logo" fit="contain" style="max-width:180px; height:90px" />
                  </div>
                </div>
              </q-card-section>
            </q-card>
          </div>
        </div>

        <q-markup-table flat bordered class="q-mt-md">
          <thead>
            <tr>
              <th class="text-left">加工項目</th>
              <th class="text-left">建議方式</th>
              <th class="text-left">評估重點</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="row in printingRows" :key="row.name">
              <td class="text-weight-medium">{{ row.name }}</td>
              <td>{{ row.method }}</td>
              <td>{{ row.note }}</td>
            </tr>
          </tbody>
        </q-markup-table>
      </section>

      <!-- 03 Surface -->
      <section id="surface" class="q-mb-xl">
        <div class="section-title">
          <span class="section-number">03</span>
          鋁板與表面處理
        </div>

        <div class="row q-col-gutter-md">
          <div class="col-12 col-md-6">
            <q-card flat bordered>
              <q-img :src="images.aluminum" :ratio="5 / 4" fit="contain" />
              <q-card-section>
                <div class="text-h6">鋁原色陽極</div>
                <q-badge color="positive">優先評估</q-badge>
                <p class="text-grey-7 q-mt-sm">
                  保留金屬質感，適合工業儀器設備風格。
                </p>
              </q-card-section>
            </q-card>
          </div>

          <div class="col-12 col-md-6">
            <q-card flat bordered>
              <q-img :src="images.iconSample" :ratio="5 / 4" fit="contain" />
              <q-card-section>
                <div class="text-h6">彩色銘版搭配</div>
                <q-badge color="info">備選製程</q-badge>
                <p class="text-grey-7 q-mt-sm">
                  適用於複雜 LOGO、漸層及彩色 ICON。
                </p>
              </q-card-section>
            </q-card>
          </div>
        </div>

        <q-banner class="bg-blue-1 text-primary q-mt-md" rounded>
          <template v-slot:avatar>
            <q-icon name="info" size="28px" />
          </template>
          建議先確認陽極表面與蝕刻填墨、銘版貼合的相容性，
          並要求廠商提供實際色樣。
        </q-banner>
      </section>

      <!-- 04 Handle -->
      <section id="handle" class="q-mb-xl">
        <div class="section-title">
          <span class="section-number">04</span>
          把手與機構配置
        </div>

        <q-card flat bordered>
          <q-img :src="images.handle" fit="contain" :ratio="16 / 9" />
          <q-card-section>
            <div class="text-h6">左右兩側把手配置</div>
            <p class="text-grey-7">
              建議保留左右對稱配置，並確認安裝位置、
              固定方式及面板背面干涉。
            </p>

            <q-markup-table flat bordered>
              <tbody>
                <tr v-for="row in handleRows" :key="row.name">
                  <td class="text-grey-7">{{ row.name }}</td>
                  <td class="text-weight-bold">{{ row.value }}</td>
                </tr>
              </tbody>
            </q-markup-table>

            <div class="row q-col-gutter-sm q-mt-md">
              <div class="col-6">
                <q-img :src="images.handleRef1" fit="contain" :ratio="5 / 4" />
              </div>
              <div class="col-6">
                <q-img :src="images.handleRef2" fit="contain" :ratio="5 / 4" />
              </div>
            </div>

            <q-banner class="bg-orange-1 text-orange-10 q-mt-md" rounded>
              請補充把手安裝孔中心座標、孔徑、
              螺牙深度及背面干涉檢查。
            </q-banner>
          </q-card-section>
        </q-card>
      </section>

      <!-- 05 CNC -->
      <section id="cnc" class="q-mb-xl">
        <div class="section-title">
          <span class="section-number">05</span>
          CNC 加工尺寸
        </div>

        <q-card flat bordered>
          <q-img :src="images.cnc" fit="contain" :ratio="16 / 9" />
          <q-card-section>
            <div class="text-h6">面板加工尺寸參考</div>
            <q-markup-table flat bordered class="q-mt-md">
              <thead>
                <tr>
                  <th class="text-left">尺寸項目</th>
                  <th class="text-right">參考尺寸</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="row in cncRows" :key="row.name">
                  <td>{{ row.name }}</td>
                  <td class="text-right text-weight-bold">
                    {{ row.value }}
                  </td>
                </tr>
              </tbody>
            </q-markup-table>

            <!-- <div class="text-subtitle1 text-weight-bold q-mt-lg">
              CNC 圖面待補項目
            </div> -->
            <!-- <q-list bordered separator>
              <q-item v-for="item in cncChecklist" :key="item">
                <q-item-section avatar>
                  <q-icon name="check_box_outline_blank" color="orange" />
                </q-item-section>
                <q-item-section>{{ item }}</q-item-section>
              </q-item>
            </q-list> -->
          </q-card-section>
        </q-card>
      </section>

      <!-- 06 Print Position -->
      <section id="position" class="q-mb-xl">
        <div class="section-title">
          <span class="section-number">06</span>
          印刷位置與 ICON 排版
        </div>

        <div class="row q-col-gutter-md">
          <div class="col-12 col-md-6">
            <q-card flat bordered>
              <q-img :src="images.centerIcon" fit="contain" :ratio="5 / 4" />
              <q-card-section>
                <div class="row items-center justify-between">
                  <div class="text-h6">方案 A：ICON 置中版</div>
                  <q-badge color="grey-7">A</q-badge>
                </div>
                <p class="text-grey-7 q-mb-none">
                  品牌視覺較集中，整體平衡感較好，
                  但底部資訊空間較受限制。
                </p>
              </q-card-section>
            </q-card>
          </div>

          <div class="col-12 col-md-6">
            <q-card flat bordered class="recommended-card">
              <q-img :src="images.edgeIcon" fit="contain" :ratio="5 / 4" />
              <q-card-section>
                <div class="row items-center justify-between">
                  <div class="text-h6">方案 B：ICON 靠邊版</div>
                  <q-badge color="positive">優先建議</q-badge>
                </div>
                <p class="text-grey-7 q-mb-none">
                  功能資訊較容易分區，適合目前測試區域
                  較多的面板設計。
                </p>
              </q-card-section>
            </q-card>
          </div>
        </div>

        <div class="col-12 col-md-6">
          <q-card flat bordered>
            <q-img :src="images.topIcon" fit="contain" :ratio="5 / 4" />
            <q-card-section>
              <div class="row items-center justify-between">
                <div class="text-h6">方案 C：頂部標題橫條化</div>
                <q-badge color="grey-7">A</q-badge>
              </div>
              <p class="text-grey-7 q-mb-none">
                字體較小
              </p>
            </q-card-section>
          </q-card>
        </div>

        <q-markup-table flat bordered class="q-mt-md">
          <thead>
            <tr>
              <th class="text-left">比較項目</th>
              <th class="text-center">A 置中版</th>
              <th class="text-center">B 靠邊版</th>
              <th class="text-center">C 標題橫條化版</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="row in iconComparison" :key="row.name">
              <td>{{ row.name }}</td>
              <td class="text-center">{{ row.a }}</td>
              <td class="text-center">{{ row.b }}</td>
            </tr>
          </tbody>
        </q-markup-table>
      </section>

      <!-- 07 Color -->
      <section id="color" class="q-mb-xl">
        <div class="section-title">
          <span class="section-number">07</span>
          文字與顏色規格
        </div>

        <q-card flat bordered>
          <q-card-section>
            <div class="text-h6 q-mb-md">品牌及產品文字規格</div>

            <q-list separator>
              <q-item v-for="item in textSpecs" :key="item.name">
                <q-item-section>
                  <q-item-label>{{ item.name }}</q-item-label>
                  <q-item-label caption>{{ item.note }}</q-item-label>
                </q-item-section>
                <q-item-section side>
                  <span class="text-weight-bold">{{ item.value }}</span>
                </q-item-section>
              </q-item>
            </q-list>

            <div class="text-subtitle1 text-weight-bold q-mt-lg">
              色彩參考
            </div>

            <div class="row q-col-gutter-md q-mt-sm">
              <div class="col-4" v-for="color in colors" :key="color.hex">
                <div class="color-swatch" :style="{ backgroundColor: color.hex }" />
                <div class="text-subtitle2 q-mt-sm">
                  {{ color.name }}
                </div>
                <div class="text-caption text-grey-7">
                  {{ color.hex }}
                </div>
              </div>
            </div>

            <q-banner class="bg-blue-1 text-primary q-mt-lg" rounded>
              HEX 色碼與 Pantone 色號並非完全等值，
              正式量產前應由廠商提供實際打樣確認。
            </q-banner>
          </q-card-section>
        </q-card>
      </section>

      <!-- Decision -->
      <section id="decision" class="q-mb-xl">
        <div class="section-title">
          <q-icon name="task_alt" color="positive" size="27px" />
          最終加工決策表
        </div>

        <q-card flat bordered>
          <q-card-section>
            <q-markup-table flat separator="horizontal">
              <thead>
                <tr>
                  <th class="text-left">項目</th>
                  <th class="text-left">第一版建議</th>
                  <th class="text-center">狀態</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="row in decisionRows" :key="row.name">
                  <td>{{ row.name }}</td>
                  <td>{{ row.value }}</td>
                  <td class="text-center">
                    <q-badge :color="statusColor(row.status)">
                      {{ row.status }}
                    </q-badge>
                  </td>
                </tr>
              </tbody>
            </q-markup-table>
          </q-card-section>
        </q-card>
      </section>

      <!-- Conclusion -->
      <q-card class="conclusion-card text-white q-mb-xl">
        <q-card-section class="q-pa-lg">
          <div class="text-overline text-blue-3">
            FINAL RECOMMENDATION
          </div>
          <div class="text-h5 text-weight-bold q-mb-md">
            最終設計建議
          </div>
          <p class="text-body1">
            保留現有面板設計，採用鋁原色陽極，
            文字與彩色 ICON 分開加工，
            ICON 優先採用靠邊版，
            並將 CNC 尺寸與印刷定位獨立標準化。
          </p>

          <q-separator dark class="q-my-md" />

          <div class="text-subtitle2">
            後續執行順序
          </div>
          <q-timeline color="blue-3" layout="dense">
            <q-timeline-entry title="01｜確認面板外觀及 ICON 位置" subtitle="完成 A / B 方案比較" />
            <q-timeline-entry title="02｜確認印刷製程及表面處理" subtitle="與展群精密確認工法及打樣" />
            <q-timeline-entry title="03｜建立正式 CNC 與印刷定位圖" subtitle="確認孔位、座標、公差及加工基準" />
          </q-timeline>
        </q-card-section>
      </q-card>

      <!-- Footer -->
      <div class="text-center text-grey-6 q-pb-xl">
        <div class="text-weight-bold">67G 04144 PANEL DESIGN REVIEW</div>
        <div class="text-caption">
          面板外觀設計暨製程可行性評估｜Version 01
        </div>
        <div class="text-caption q-mt-xs">
          Preliminary Evaluation — Subject to Supplier Confirmation
        </div>
      </div>

    </div>

    <!-- Back to top -->
    <q-page-sticky position="bottom-right" :offset="[18, 18]">
      <q-btn round color="primary" icon="keyboard_arrow_up" @click="scrollTop" />
    </q-page-sticky>

  </q-page>
</template>

<script setup>
import { computed } from 'vue'

const images = {
  overall:
    'https://lh3.googleusercontent.com/d/1PxwOZ3D1dG0cloUy3k0gKXvHBzGGE-X4=w1200',

  iconSample:
    'https://lh3.googleusercontent.com/d/1gUDqWy5oIOJ40hYKFA9pk_OzEy3cVOUF=w1200',

  logo:
    'https://media.licdn.com/dms/image/v2/C4D0BAQH8HfFxtUD3Mw/company-logo_200_200/company-logo_200_200/0/1631328497201?e=2147483647&v=beta&t=wz3CgQySZfM4xDqm0LKYSBXPCQmrJwQpp261O1MUaFY',

  aluminum:
    'https://lh3.googleusercontent.com/d/12fFrzQYT1jevo1V46XFIW1aw6KoeNk-Q=w1200',

  handle:
    'https://lh3.googleusercontent.com/d/1vi92WtNt8tquh3Y-Pmtd6vMweoepJgQK=w1200',

  handleRef1:
    'https://lh3.googleusercontent.com/d/1VLK5r4gcoGZaRNqyLciUBBXRNcJR6FQS=w1200',

  handleRef2:
    'https://lh3.googleusercontent.com/d/1X6KBukHbEA7aCritB0HsG3Kemn9N0Pw2=w1200',

  cnc:
    'https://lh3.googleusercontent.com/d/1wS8Es9h9EwHRJpaGaxYaEkeGjDJywsgV=w1200',

  printPosition:
    'https://lh3.googleusercontent.com/d/1EosKb_NKiMnJCfSZZ0zUCY9lXete-FEO=w1200',

  printPosition2:
    'https://lh3.googleusercontent.com/d/1Kon69JNJIn42oUkajOfHNvQrQn_95F1-=w1200',

  centerIcon:
    'https://lh3.googleusercontent.com/d/1Kon69JNJIn42oUkajOfHNvQrQn_95F1-=w1200',
  // 'https://lh3.googleusercontent.com/d/1m_f1m_0uUq580CnZv2GDvQIzNTelNOX7=w1200',

  edgeIcon:
    // 'https://lh3.googleusercontent.com/d/1bRWxVLMK9GPGeblLW-UaOiuNxA410TRZ=w1200'
    'https://lh3.googleusercontent.com/d/1m_f1m_0uUq580CnZv2GDvQIzNTelNOX7=w1200',
  topIcon:
    // 'https://lh3.googleusercontent.com/d/1bRWxVLMK9GPGeblLW-UaOiuNxA410TRZ=w1200'
    'https://lh3.googleusercontent.com/d/1bRWxVLMK9GPGeblLW-UaOiuNxA410TRZ=w1200',

}

const summary = [
  { icon: 'dashboard', title: '面板設計', value: '4 × 7 測試區域' },
  { icon: 'print', title: '印刷方式', value: '雷射 / 蝕刻 / 銘版' },
  { icon: 'handyman', title: '機構配置', value: '左右把手' },
  { icon: 'architecture', title: 'CNC 尺寸', value: '485 × 376.5 mm' }
]

const printingRows = [
  { name: '一般文字', method: '雷射雕刻', note: '簡潔、耐久' },
  { name: '彩色文字', method: '蝕刻填墨', note: '確認色彩與細節' },
  { name: '品牌 LOGO', method: '彩色銘版', note: '適合漸層及彩色圖案' },
  { name: '小型 ICON', method: '彩色銘版', note: '避免細節失真' }
]

const handleRows = [
  { name: '把手長度', value: '130 mm' },
  { name: '中心距', value: '120 mm' },
  { name: '高度', value: '40 mm' },
  { name: '管徑', value: 'Ø10 mm' },
  { name: '螺牙', value: 'M5' },
  { name: '材質', value: '304 不鏽鋼' }
]

const cncRows = [
  { name: '面板外框寬度', value: '485 mm' },
  { name: '面板外框高度', value: '376.5 mm' },
  // { name: '內部參考寬度', value: '465 mm' },
  // { name: '左側參考尺寸', value: '76.5 mm' },
  { name: '厚度尺寸', value: '3 mm' }
]

const cncChecklist = [
  '安裝孔 X / Y 中心座標',
  '把手安裝孔尺寸與螺牙深度',
  '面板外框與內部加工區基準',
  'CNC 加工公差',
  '板材厚度及倒角要求',
  '面板背面機構干涉檢查'
]

const iconComparison = [
  { name: '視覺平衡', a: '較好', b: '需注意' },
  { name: '品牌識別', a: '較醒目', b: '較低調' },
  { name: '底部資訊', a: '較擁擠', b: '較有彈性' },
  { name: '專業儀器感', a: '強調品牌', b: '強調功能' },
  { name: '後續擴充', a: '較受限', b: '較有彈性' }
]

const textSpecs = [
  { name: '品牌名稱', value: 'GHIATEK', note: '品牌識別' },
  { name: '產品名稱', value: 'Multiport Test Set', note: '統一字型及字重' },
  { name: '規格文字', value: '67GHz / 144Ports', note: '提高辨識度' },
  { name: '功能說明', value: 'Radial RF Switches Inside.', note: '保持較小字級' }
]

const colors = [
  { name: 'Green', hex: '#525246' },
  { name: 'Black', hex: '#191B16' },
  { name: 'White', hex: '#FFFFFF' }
]

const decisionRows = [
  { name: '面板材質', value: '鋁板', status: '待確認' },
  { name: '表面處理', value: '鋁原色陽極', status: '優先評估' },
  { name: '一般文字', value: '雷射雕刻', status: '待打樣' },
  { name: '彩色文字', value: '蝕刻填墨', status: '待確認' },
  { name: 'ICON', value: '彩色銘版', status: '優先評估' },
  { name: 'LOGO 檔案', value: 'SVG 向量圖', status: '準備提供' },
  { name: '把手', value: '304 不鏽鋼', status: '待確認' },
  { name: 'ICON 位置', value: '靠邊版', status: '建議採用' },
  { name: 'CNC 尺寸', value: '485 × 376.5 mm', status: '待圖面確認' }
]

function statusColor(status) {
  if (status === '優先評估' || status === '建議採用') {
    return 'positive'
  }
  if (status === '準備提供') {
    return 'info'
  }
  return 'orange'
}

function scrollTop() {
  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  })
}
</script>

<style scoped>
.container {
  width: 100%;
  max-width: 1180px;
  margin: 0 auto;
  padding-left: 20px;
  padding-right: 20px;
}

.hero-section {
  background: linear-gradient(120deg, #142638 0%, #263f59 65%, #315878 100%);
}

.section-title {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 23px;
  font-weight: 700;
  color: #203449;
  margin-bottom: 18px;
  padding-bottom: 12px;
  border-bottom: 2px solid #dce5ed;
}

.section-number {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border-radius: 8px;
  background: #244b70;
  color: white;
  font-size: 15px;
}

.summary-card {
  height: 100%;
  background: #f0f5fa;
  border-radius: 10px;
}

.design-image {
  background: white;
  min-height: 240px;
}

.recommended-card {
  border: 2px solid #21a179;
}

.conclusion-card {
  background: linear-gradient(135deg, #18354d, #285879);
  border-radius: 12px;
}

.color-swatch {
  width: 100%;
  height: 65px;
  border: 1px solid #d0d0d0;
  border-radius: 8px;
}

q-markup-table {
  border-radius: 8px;
}

@media (max-width: 600px) {
  .container {
    padding-left: 12px;
    padding-right: 12px;
  }

  .section-title {
    font-size: 19px;
  }

  .hero-section .text-h3 {
    font-size: 34px;
  }
}
</style>
