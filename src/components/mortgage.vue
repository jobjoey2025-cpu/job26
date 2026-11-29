<template>
  <q-page class="q-pa-md bg-grey-2">
    <div class="page-wrap">
      <div class="row items-center justify-between q-mb-md">
        <div>
          <div class="text-overline text-primary">
            PERSONAL FINANCE / HOME LOAN
          </div>
          <div class="text-h4 text-weight-bold">蘇澳老屋房貸規劃</div>
          <div class="text-caption text-grey-7">
            目標：貸款 300 萬｜30 年期｜月付不超過 NT$12,000
          </div>
        </div>
        <q-chip color="primary" text-color="white" icon="flag">規劃中</q-chip>
      </div>

      <q-banner rounded class="bg-blue-1 text-blue-grey-10 q-mb-md">
        <template #avatar><q-icon name="lightbulb" color="primary" /></template>
        核心策略：先取得銀行對老屋與土地的預估鑑價及年限評估，再正式送件；保留現金，之後視收入逐年提前還本金。
      </q-banner>

      <div class="row q-col-gutter-md q-mb-md">
        <div v-for="item in summary" :key="item.label" class="col-6 col-md-3">
          <q-card flat bordered class="full-height">
            <q-card-section>
              <div class="text-caption text-grey-7">{{ item.label }}</div>
              <div class="text-h5 text-weight-bold q-mt-xs">
                {{ item.value }}
              </div>
              <div class="text-caption text-grey-6">{{ item.note }}</div>
            </q-card-section>
          </q-card>
        </div>
      </div>

      <q-card flat bordered class="q-mb-md">
        <q-card-section>
          <div class="text-h6 text-weight-bold">房貸月付試算</div>
          <div class="text-caption text-grey-7">
            本息平均攤還；依貸款金額、年限與年利率即時計算。
          </div>
          <div class="row q-col-gutter-lg q-mt-sm">
            <div class="col-12 col-md-4">
              <div class="row justify-between">
                <span>貸款金額</span><b>{{ money(principal) }}</b>
              </div>
              <q-slider
                v-model="principal"
                :min="2000000"
                :max="4000000"
                :step="100000"
                label
                color="primary"
              />
              <div class="row justify-between text-caption text-grey-6">
                <span>200 萬</span><span>400 萬</span>
              </div>
            </div>
            <div class="col-12 col-md-4">
              <div class="row justify-between">
                <span>貸款年限</span><b>{{ years }} 年</b>
              </div>
              <q-slider
                v-model="years"
                :min="10"
                :max="30"
                :step="1"
                label
                color="primary"
              />
              <div class="row justify-between text-caption text-grey-6">
                <span>10 年</span><span>30 年</span>
              </div>
            </div>
            <div class="col-12 col-md-4">
              <div class="row justify-between">
                <span>年利率</span><b>{{ rate.toFixed(2) }}%</b>
              </div>
              <q-slider
                v-model="rate"
                :min="1.5"
                :max="4"
                :step="0.05"
                label
                color="primary"
              />
              <div class="row justify-between text-caption text-grey-6">
                <span>1.5%</span><span>4.0%</span>
              </div>
            </div>
          </div>
          <q-separator class="q-my-md" />
          <div class="row items-center q-col-gutter-md">
            <div class="col-12 col-md-4">
              <div class="text-caption text-grey-7">預估每月本息</div>
              <div
                class="text-h4 text-weight-bold"
                :class="
                  monthlyPayment <= 12000 ? 'text-positive' : 'text-negative'
                "
              >
                {{ money(monthlyPayment) }}
              </div>
              <q-chip
                :color="monthlyPayment <= 12000 ? 'positive' : 'negative'"
                text-color="white"
                dense
              >
                {{ monthlyPayment <= 12000 ? "符合月付上限" : "超過月付上限" }}
              </q-chip>
            </div>
            <div class="col-12 col-md-4">
              <div class="text-caption text-grey-7">總還款金額</div>
              <div class="text-h6 text-weight-bold">
                {{ money(monthlyPayment * years * 12) }}
              </div>
            </div>
            <div class="col-12 col-md-4">
              <div class="text-caption text-grey-7">估算總利息</div>
              <div class="text-h6 text-weight-bold">
                {{ money(monthlyPayment * years * 12 - principal) }}
              </div>
            </div>
          </div>
          <q-markup-table flat dense class="q-mt-md">
            <thead>
              <tr>
                <th class="text-left">年利率</th>
                <th class="text-right">30 年期月付（300 萬）</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="row in rateExamples" :key="row.rate">
                <td>{{ row.rate }}%</td>
                <td class="text-right">
                  {{ money(payment(3000000, 30, row.rate)) }}
                </td>
              </tr>
            </tbody>
          </q-markup-table>
          <div class="text-caption text-grey-6 q-mt-sm">
            試算為概算，未包含開辦費、保險、帳管費及個別銀行計息規則；實際金額以銀行核准條件為準。
          </div>
        </q-card-section>
      </q-card>

      <q-card flat bordered class="q-mb-md">
        <q-card-section>
          <div class="text-h6 text-weight-bold">目前條件與房屋資料</div>
          <div class="row q-col-gutter-md q-mt-xs">
            <div class="col-12 col-md-6">
              <q-list bordered separator>
                <q-item v-for="row in applicantInfo" :key="row[0]">
                  <q-item-section
                    ><q-item-label caption>{{ row[0] }}</q-item-label
                    ><q-item-label>{{ row[1] }}</q-item-label></q-item-section
                  >
                </q-item>
              </q-list>
            </div>
            <div class="col-12 col-md-6">
              <q-list bordered separator>
                <q-item v-for="row in propertyInfo" :key="row[0]">
                  <q-item-section
                    ><q-item-label caption>{{ row[0] }}</q-item-label
                    ><q-item-label>{{ row[1] }}</q-item-label></q-item-section
                  >
                </q-item>
              </q-list>
            </div>
          </div>
        </q-card-section>
      </q-card>

      <q-card flat bordered class="q-mb-md">
        <q-card-section>
          <div class="text-h6 text-weight-bold">鑑價與貸款成數情境</div>
          <div class="text-caption text-grey-7 q-mb-sm">
            以成交價 400 萬、目標貸款 300 萬估算，目標成數為 75%。
          </div>
          <q-markup-table flat bordered>
            <thead>
              <tr>
                <th class="text-left">鑑價情境</th>
                <th class="text-right">房屋鑑價</th>
                <th class="text-right">300 萬所需成數</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="row in valuationScenarios" :key="row.name">
                <td>
                  {{ row.name }}
                  <div class="text-caption text-grey-6">{{ row.note }}</div>
                </td>
                <td class="text-right">{{ money(row.value) }}</td>
                <td class="text-right">
                  {{ ((3000000 / row.value) * 100).toFixed(1) }}%
                </td>
              </tr>
            </tbody>
          </q-markup-table>
          <q-banner dense rounded class="bg-orange-1 text-orange-10 q-mt-md">
            <template #avatar><q-icon name="warning" /></template>
            若銀行鑑價 350 萬，貸 300 萬等於約 85.7%
            成數，可能不易核准；關鍵在銀行是否接受老屋擔保品及 75% 左右成數。
          </q-banner>
        </q-card-section>
      </q-card>

      <q-card flat bordered class="q-mb-md">
        <q-card-section>
          <div class="text-h6 text-weight-bold">申請文件檢查清單</div>
          <div class="text-caption text-grey-7 q-mb-sm">
            勾選後會保留在目前頁面狀態；送件前再依銀行要求確認。
          </div>
          <div
            v-for="group in documentGroups"
            :key="group.title"
            class="q-mb-md"
          >
            <div class="text-subtitle1 text-weight-bold">{{ group.title }}</div>
            <div class="row q-col-gutter-sm">
              <div
                v-for="doc in group.items"
                :key="doc"
                class="col-12 col-sm-6 col-md-4"
              >
                <q-checkbox
                  v-model="checkedDocs"
                  :val="doc"
                  :label="doc"
                  dense
                />
              </div>
            </div>
          </div>
          <q-linear-progress
            :value="checkedDocs.length / allDocuments.length"
            color="positive"
            rounded
          />
          <div class="text-caption text-grey-7 q-mt-xs">
            已完成 {{ checkedDocs.length }} / {{ allDocuments.length }} 項
          </div>
        </q-card-section>
      </q-card>

      <q-card flat bordered class="q-mb-md">
        <q-card-section>
          <div class="text-h6 text-weight-bold">建議詢問銀行順序</div>
          <q-list separator>
            <q-item v-for="(bank, index) in banks" :key="bank.name">
              <q-item-section avatar
                ><q-avatar color="primary" text-color="white">{{
                  index + 1
                }}</q-avatar></q-item-section
              >
              <q-item-section>
                <q-item-label class="text-weight-bold">{{
                  bank.name
                }}</q-item-label>
                <q-item-label caption>{{ bank.focus }}</q-item-label>
                <q-item-label caption
                  >{{ bank.address }}｜{{ bank.phone }}</q-item-label
                >
              </q-item-section>
              <q-item-section side
                ><q-checkbox
                  v-model="contactedBanks"
                  :val="bank.name"
                  label="已詢問"
              /></q-item-section>
            </q-item>
          </q-list>
          <q-banner dense class="bg-grey-2 q-mt-md">
            建議先詢問土地銀行蘇澳分行，確認土地與 50
            年以上老屋能否合併鑑價，再比較合庫、第一銀行的年限、成數及利率。
          </q-banner>
        </q-card-section>
      </q-card>

      <q-card flat bordered class="q-mb-md">
        <q-card-section>
          <div class="text-h6 text-weight-bold">銀行詢價話術</div>
          <div class="text-caption text-grey-7 q-mb-sm">
            可直接複製後傳給銀行或作為電話詢問稿。
          </div>
          <q-input v-model="bankScript" type="textarea" outlined autogrow />
          <div class="row justify-end q-mt-sm">
            <q-btn
              color="primary"
              icon="content_copy"
              label="複製詢價內容"
              @click="copyScript"
            />
          </div>
        </q-card-section>
      </q-card>

      <q-card flat bordered class="q-mb-md">
        <q-card-section>
          <div class="text-h6 text-weight-bold">
            附近成交參考（原始筆記整理）
          </div>
          <q-markup-table flat bordered>
            <thead>
              <tr>
                <th class="text-left">地址</th>
                <th class="text-right">屋齡</th>
                <th class="text-right">建物坪數</th>
                <th class="text-right">成交價</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="row in transactions" :key="row.address">
                <td>{{ row.address }}</td>
                <td class="text-right">{{ row.age }}</td>
                <td class="text-right">{{ row.area }}</td>
                <td class="text-right">{{ row.price }}</td>
              </tr>
            </tbody>
          </q-markup-table>
          <div class="text-caption text-grey-6 q-mt-sm">
            筆記記載聖湖里成交中位單價約 8.9 萬元／坪，常見區間約 4.3～16
            萬元／坪；個案仍須以最新實價登錄及銀行鑑價確認。
          </div>
        </q-card-section>
      </q-card>

      <q-card flat bordered class="q-mb-md">
        <q-card-section>
          <div class="text-h6 text-weight-bold">提前還款與現金保留策略</div>
          <q-banner dense rounded class="bg-green-1 text-green-10 q-mb-md">
            優先保留緊急預備金，不要為了降低利息而把現金全部投入提前還款。
          </q-banner>
          <q-markup-table flat bordered>
            <thead>
              <tr>
                <th class="text-left">時間</th>
                <th class="text-left">建議策略</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="row in repaymentPlan" :key="row.time">
                <td>{{ row.time }}</td>
                <td>{{ row.action }}</td>
              </tr>
            </tbody>
          </q-markup-table>
          <div class="text-subtitle2 text-weight-bold q-mt-md">
            第 5 年提前還款情境
          </div>
          <q-markup-table flat dense>
            <thead>
              <tr>
                <th class="text-left">提前還本金</th>
                <th class="text-right">筆記估算剩餘本金</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="row in earlyRepayment" :key="row.amount">
                <td>{{ row.amount }}</td>
                <td class="text-right">{{ row.balance }}</td>
              </tr>
            </tbody>
          </q-markup-table>
          <div class="text-body2 q-mt-sm">
            部分還本後，可詢問銀行兩種方式：A. 維持原到期日、降低月付；B.
            維持原月付、縮短年限。若未來收入可能下降，A 較能降低現金流壓力。
          </div>
          <q-expansion-item
            label="提前清償前要確認的事項"
            icon="rule"
            header-class="text-weight-bold"
          >
            <q-list dense>
              <q-item v-for="item in prepaymentNotes" :key="item"
                ><q-item-section>{{ item }}</q-item-section></q-item
              >
            </q-list>
          </q-expansion-item>
        </q-card-section>
      </q-card>

      <q-card flat bordered>
        <q-card-section>
          <div class="text-h6 text-weight-bold">下一步行動</div>
          <q-list separator>
            <q-item v-for="task in nextSteps" :key="task">
              <q-item-section avatar
                ><q-icon name="task_alt" color="primary"
              /></q-item-section>
              <q-item-section>{{ task }}</q-item-section>
            </q-item>
          </q-list>
        </q-card-section>
      </q-card>

      <div class="text-caption text-grey-6 q-mt-md">
        備註：本頁將個人筆記整理為規劃工具，不代表銀行承諾核貸或正式財務建議。利率、鑑價、貸款成數與年限均以銀行最新審核結果為準。
      </div>
    </div>
  </q-page>
</template>

<script setup>
import { computed, ref } from "vue";
import { copyToClipboard, useQuasar } from "quasar";

const $q = useQuasar();

const summary = [
  { label: "目標貸款", value: "NT$300 萬", note: "購買蘇澳中古屋" },
  { label: "目標年限", value: "30 年", note: "先確認老屋可貸年限" },
  { label: "月付上限", value: "NT$12,000", note: "本息平均攤還" },
  { label: "利率目標", value: "2.3～2.5%", note: "詢價參考區間" },
];

const applicantInfo = [
  ["月收入", "約 NT$50,000～70,000"],
  ["名下既有房屋", "有；原房貸已清償"],
  ["既有房屋取得方式", "繼承取得"],
  ["現有負債", "需提供貸款及信用卡負債資料"],
];
const propertyInfo = [
  ["購屋地點", "宜蘭縣蘇澳鎮聖湖里"],
  ["房屋類型", "透天厝／中古屋"],
  ["預估成交價", "約 NT$4,000,000"],
  ["建物坪數", "約 20～30 坪"],
  ["土地坪數", "50 坪以上"],
  ["屋齡", "40 年以上，部分比較案例約 48～50 年"],
];

const principal = ref(3000000);
const years = ref(30);
const rate = ref(2.5);
const payment = (amount, term, annualRate) => {
  const n = term * 12;
  const r = annualRate / 100 / 12;
  return r === 0 ? amount / n : (amount * r) / (1 - Math.pow(1 + r, -n));
};
const monthlyPayment = computed(() =>
  payment(principal.value, years.value, rate.value)
);
const money = (value) =>
  new Intl.NumberFormat("zh-TW", {
    style: "currency",
    currency: "TWD",
    maximumFractionDigits: 0,
  }).format(Math.round(value));
const rateExamples = [{ rate: 2.3 }, { rate: 2.5 }, { rate: 2.6 }];

const valuationScenarios = [
  {
    name: "保守",
    value: 3500000,
    note: "屋況普通、土地使用條件或老屋折價因素較多",
  },
  {
    name: "中性",
    value: 4000000,
    note: "土地權利完整、住宅用途正常，成交價接近行情",
  },
  {
    name: "樂觀",
    value: 4500000,
    note: "土地住宅使用價值較高、臨路及屋況條件良好",
  },
];

const documentGroups = [
  {
    title: "A. 個人身分文件",
    items: [
      "身分證正反面影本",
      "第二證件（健保卡或駕照）",
      "戶籍謄本或戶口名簿（銀行要求時）",
      "印章",
      "配偶資料（銀行要求時）",
    ],
  },
  {
    title: "B. 收入及財力證明",
    items: [
      "最近 6 個月薪轉存摺",
      "最近 3～6 個月薪資單",
      "最近一年所得清單",
      "最近一年扣繳憑單",
      "其他收入或存款證明",
      "勞保投保資料",
      "現有貸款及信用卡負債資料",
      "自備款存款證明",
    ],
  },
  {
    title: "C. 房屋及購屋文件",
    items: [
      "房屋買賣契約書",
      "土地所有權狀",
      "建物所有權狀",
      "土地及建物登記謄本",
      "建物平面圖（如有）",
      "房屋地址及坪數",
      "房屋現況照片（建議準備）",
      "繼承取得原屋證明",
    ],
  },
];
const allDocuments = documentGroups.flatMap((group) => group.items);
const checkedDocs = ref([]);
const banks = [
  {
    name: "土地銀行蘇澳分行",
    focus: "優先確認土地與老屋合併鑑價、50 年以上建物承作條件及可貸年限。",
    address: "宜蘭縣蘇澳鎮太平路 17 號",
    phone: "03-996-1100",
  },
  {
    name: "合作金庫蘇澳分行",
    focus: "比較中古屋貸款年限、貸款成數與老屋擔保品條件。",
    address: "宜蘭縣蘇澳鎮漁港路 56 號",
    phone: "03-996-2521",
  },
  {
    name: "第一銀行蘇澳分行",
    focus: "比較一般購屋房貸利率、鑑價及貸款期限。",
    address: "宜蘭縣蘇澳鎮中山路一段 12 號",
    phone: "03-996-2711",
  },
  {
    name: "臺灣銀行",
    focus: "詢問老屋鑑價及貸款年限。",
    address: "請洽當地分行",
    phone: "請自行確認",
  },
];
const contactedBanks = ref([]);

const bankScript =
  ref(`您好，我想申請中古屋購屋房貸，想先詢問擔保品條件及貸款試算。

預計貸款金額：300 萬元
希望貸款年限：30 年
每月本息攤還：不超過 12,000 元
希望利率：2.3%～2.5% 左右
房屋地點：宜蘭縣蘇澳鎮聖湖里
房屋類型：透天厝，屋齡 40 年以上
成交價格：約 400 萬元
建物坪數：約 20～30 坪
土地坪數：50 坪以上
個人月收入：約 5～7 萬元
名下另有繼承取得房屋，原房貸已清償。

想請問：
1. 這種屋齡及土地條件是否可承作 30 年房貸？
2. 是否有機會核貸 300 萬元？可貸成數如何認定？
3. 可否先做房屋預估鑑價及貸款年限評估？
4. 目前可提供的實際核准利率及相關費用為何？
5. 是否有提前清償綁約期或違約金？
6. 部分提前還本金時，可否選擇降低月付或縮短年限？

謝謝。`);
const copyScript = async () => {
  try {
    await copyToClipboard(bankScript.value);
    $q.notify({ type: "positive", message: "詢價內容已複製" });
  } catch {
    $q.notify({ type: "negative", message: "複製失敗，請手動選取文字" });
  }
};

const transactions = [
  {
    address: "聖湖路 1 巷 28 號",
    age: "48.3 年",
    area: "23.89 坪",
    price: "160 萬",
  },
  {
    address: "聖湖路 1 巷 22 號",
    age: "48.3 年",
    area: "24.22 坪",
    price: "170 萬",
  },
  {
    address: "志成路 358 號",
    age: "33.3 年",
    area: "36.43 坪",
    price: "350 萬",
  },
  {
    address: "聖賢路 39 巷 2 號",
    age: "約 48 年",
    area: "29.8 坪",
    price: "380 萬",
  },
  {
    address: "金湖街 81 號",
    age: "48.7 年",
    area: "41.81 坪",
    price: "515 萬",
  },
];
const repaymentPlan = [
  { time: "第 1～3 年", action: "先保留現金，不急著提前還款。" },
  { time: "第 4～5 年", action: "視收入及存款，評估提前還款 10～30 萬元。" },
  { time: "第 6～10 年", action: "再評估提前還款 30～50 萬元。" },
  { time: "第 10 年後", action: "依退休及生活資金需求，決定是否加速清償。" },
];
const earlyRepayment = [
  { amount: "未提前還款", balance: "約 263 萬元" },
  { amount: "提前還款 10 萬", balance: "約 253 萬元" },
  { amount: "提前還款 30 萬", balance: "約 233 萬元" },
  { amount: "提前還款 50 萬", balance: "約 213 萬元" },
  { amount: "提前還款 100 萬", balance: "約 163 萬元" },
];
const prepaymentNotes = [
  "確認綁約期間；部分房貸前 2～3 年限制提前清償。",
  "確認提前還款違約金及計算方式。",
  "確認部分還本後，能否選擇降低月付或縮短貸款年限。",
  "確認每次提前還款的最低金額限制。",
  "全部清償後，需辦理抵押權塗銷。",
];
const nextSteps = [
  "整理土地及建物謄本、房屋地址，先向土地銀行申請擔保品預審。",
  "明確說明土地完整持有 50 坪以上、建物屋齡 40 年以上及道路可通行情況。",
  "請銀行先確認是否願意承作，以及是否可能提供 30 年期。",
  "再向合作金庫、第一銀行詢問相同條件，取得可比較的鑑價、成數、利率及月付試算。",
  "確認 300 萬貸款與月付上限可行後，再準備正式送件文件。",
];
</script>

<style scoped>
.page-wrap {
  max-width: 1100px;
  margin: 0 auto;
}
.q-card {
  border-radius: 14px;
}
</style>
