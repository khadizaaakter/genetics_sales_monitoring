<template>
  <MainLayout>
    <div class="p-0">
      <div class="flex flex-wrap items-center justify-end gap-3 mb-1">
        <a-button
          type="primary"
          class="flex items-center gap-1 bg-[#2d2d61]"
          :disabled="loading || !rows.length"
          @click="exportToExcel"
        >
          <FileExcelOutlined /> Export to Excel
        </a-button>
      </div>

      <!-- Filter bar -->
      <div
        class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3 bg-white rounded-lg mb-4"
      >
        <div>
          <label class="block text-sm font-medium text-gray-600 mb-1">As of Date</label>
          <a-date-picker
            v-model:value="filters.asOfDate"
            class="w-full"
            placeholder="As of"
            value-format="YYYY-MM-DD"
            :allow-clear="false"
          />
        </div>
        <div v-for="f in filterFields()" :key="f.key">
          <label class="block text-sm font-medium text-gray-600 mb-1">{{ f.label }}</label>
          <a-select
            v-model:value="filters[f.key]"
            class="w-full"
            show-search
            allow-clear
            :filter-option="filterOption"
            :options="opts[f.key]"
            :placeholder="f.placeholder"
            :disabled="f.disabled"
            :loading="optLoading[f.key]"
            @change="onFilterChange(f.key)"
          />
        </div>
        <div class="flex items-end gap-2">
          <a-button
            type="primary"
            class="bg-[#2d2d61]"
            :loading="loading"
            @click="loadReport"
          >
            Load
          </a-button>
          <a-button @click="resetFilters" :disabled="loading">Reset</a-button>
        </div>
      </div>

      <!-- Table -->
      <div class="bg-white rounded-lg border border-gray-200 overflow-x-auto">
        <table class="report-table min-w-full text-sm">
          <thead>
            <tr class="bg-[#f8f9fc] text-gray-600 font-semibold border-b border-gray-200">
              <th
                v-for="c in COLUMNS"
                :key="c.key"
                class="py-3 px-3 whitespace-nowrap"
                :class="alignClass(c)"
              >
                {{ c.label }}
              </th>
            </tr>
          </thead>
          <tbody class="text-gray-800">
            <tr v-if="loading">
              <td :colspan="COLUMNS.length" class="py-6 text-center">
                <a-spin />
              </td>
            </tr>
            <tr v-else-if="!rows.length">
              <td :colspan="COLUMNS.length" class="py-6 text-center">
                <a-empty description="No records found" />
              </td>
            </tr>
            <template v-else>
              <tr
                v-for="r in pagedRows()"
                :key="r['Dealer Code']"
                class="border-b border-gray-100 hover:bg-gray-50"
              >
                <td
                  v-for="c in COLUMNS"
                  :key="c.key"
                  class="py-2 px-3 whitespace-nowrap"
                  :class="[alignClass(c), c.risk && Number(r[c.key]) > 0 ? 'text-red-600 font-semibold' : '']"
                >
                  {{ spText(r[c.key]) }}
                </td>
              </tr>
            </template>
          </tbody>
        </table>
      </div>

      <!-- Pagination -->
      <div v-if="rows.length" class="flex justify-end mt-4">
        <a-pagination
          :current="currentPage"
          :page-size="pageSize"
          :total="rows.length"
          :show-size-changer="true"
          :page-size-options="['10', '20', '50', '100']"
          @change="handlePageChange"
        />
      </div>
    </div>
  </MainLayout>
</template>

<script setup>
import { ref, reactive, onMounted } from "vue";
import axios from "axios";
import MainLayout from "@/components/layout/MainLayout.vue";
import { apiBase } from "@/config";
import { getTokenConfig } from "@/utilities/tokenConfig";
import { showNotification } from "@/utilities/notification";
import { FileExcelOutlined } from "@ant-design/icons-vue";
import * as XLSX from "xlsx";
import { saveAs } from "file-saver";

// Columns of dbo.sp_Rpt_DealerPaymentDueAging, in SP order. `key` = SP column name.
// `num` = exported to Excel as a number. `risk` = shown in red when above 0.
// `excel: false` = shown on screen only.
const COLUMNS = [
  { key: "Serial", label: "SL", align: "center", excel: false },
  { key: "AM Name", label: "AM Name", wch: 22 },
  { key: "MO Name", label: "MO Name", wch: 22 },
  { key: "Dealer Name", label: "Dealer Name", wch: 30 },
  { key: "Dealer Code", label: "Dealer Code", wch: 13 },
  { key: "Total Purchase", label: "Total Purchase (Tk)", align: "right", num: true, wch: 18 },
  { key: "Total Payment", label: "Total Payment (Tk)", align: "right", num: true, wch: 18 },
  { key: "Outstanding Due", label: "Outstanding Due (Tk)", align: "right", num: true, wch: 20 },
  { key: "Due 0-7 Days", label: "Due 0-7 Days (Tk)", align: "right", num: true, wch: 17 },
  { key: "Due 8-15 Days", label: "Due 8-15 Days (Tk)", align: "right", num: true, wch: 18 },
  { key: "Due 16-30 Days", label: "Due 16-30 Days (Tk)", align: "right", num: true, wch: 19 },
  { key: "Due 31+ Days", label: "Due 31+ Days (Tk)", align: "right", num: true, risk: true, wch: 17 },
  { key: "Oldest Outstanding Purchase Date", label: "Oldest Outstanding Purchase Date", wch: 30 },
];
const EXCEL_COLUMNS = COLUMNS.filter((c) => c.excel !== false);

const alignClass = (c) =>
  c.align === "right" ? "text-right" : c.align === "center" ? "text-center" : "text-left";

const pad = (n) => String(n).padStart(2, "0");
const today = () => {
  const d = new Date();
  return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;
};

const filters = reactive({
  asOfDate: today(),
  am: undefined,
  mo: undefined,
  dealer: undefined,
});
// As of Date of the rows currently shown (used in the export file name).
const appliedAsOf = ref(null);

const rows = ref([]);
const loading = ref(false);
const currentPage = ref(1);
const pageSize = ref(20);

// SP values are shown exactly as returned; NULL / empty shows "-".
const spText = (v) => (v === null || v === undefined || v === "" ? "-" : v);

// ---------------- Dropdowns (sp_GeneticsDashboard_Filters) ----------------
// Cascade: AM → MO → Dealer (each needs its parent picked).
const opts = reactive({ am: [], mo: [], dealer: [] });
const optLoading = reactive({ am: false, mo: false, dealer: false });

const FILTER_SP = {
  am: { type: "AM", row: (r) => ({ value: r.AM, label: r.AMName }) },
  mo: { type: "MO", row: (r) => ({ value: r.MO, label: r.MOName }) },
  dealer: {
    type: "DEALER",
    row: (r) => ({ value: r.DealerCode, label: `${r.DealerName} (${r.DealerCode})` }),
  },
};

const filterFields = () => [
  { key: "am", label: "AM", placeholder: "All AMs", disabled: false },
  { key: "mo", label: "MO", placeholder: filters.am ? "All MOs" : "Select AM first", disabled: !filters.am },
  {
    key: "dealer",
    label: "Dealer",
    placeholder: filters.mo ? "All Dealers" : "Select MO first",
    disabled: !filters.mo,
  },
];

const filterOption = (input, option) =>
  String(option?.label ?? "").toLowerCase().includes(String(input).toLowerCase());

const optSeq = {};
const loadOptions = async (key) => {
  const seq = (optSeq[key] = (optSeq[key] ?? 0) + 1);
  const { type, row } = FILTER_SP[key];
  optLoading[key] = true;
  try {
    const res = await axios.post(
      `${apiBase}/genetics_dashboard_filters`,
      { type, am: filters.am || null, mo: filters.mo || null },
      getTokenConfig()
    );
    if (seq !== optSeq[key]) return;
    opts[key] = res?.data?.status === 1 ? (res.data.data ?? []).map(row) : [];
  } catch (err) {
    if (seq !== optSeq[key]) return;
    opts[key] = [];
  } finally {
    if (seq === optSeq[key]) optLoading[key] = false;
  }
};

// Changing a parent clears its children, then loads the next level.
const CHILDREN = { am: ["mo", "dealer"], mo: ["dealer"], dealer: [] };
const NEXT_LEVEL = { am: "mo", mo: "dealer" };
const onFilterChange = (key) => {
  for (const child of CHILDREN[key]) {
    filters[child] = undefined;
    opts[child] = [];
  }
  const next = NEXT_LEVEL[key];
  if (next && filters[key]) loadOptions(next);
};

// ---------------- Report ----------------
const pagedRows = () => {
  const start = (currentPage.value - 1) * pageSize.value;
  return rows.value.slice(start, start + pageSize.value);
};

const handlePageChange = (page, size) => {
  if (size !== pageSize.value) {
    pageSize.value = size;
    currentPage.value = 1;
    return;
  }
  currentPage.value = page;
};

const loadReport = async () => {
  loading.value = true;
  currentPage.value = 1;
  try {
    const res = await axios.post(
      `${apiBase}/rpt_dealer_payment_due_aging`,
      {
        as_of_date: filters.asOfDate || null,
        am: filters.am || null,
        mo: filters.mo || null,
        dealer_code: filters.dealer || null,
      },
      getTokenConfig()
    );
    if (res?.data?.status === 1) {
      rows.value = Array.isArray(res.data.data) ? res.data.data : [];
      appliedAsOf.value = filters.asOfDate || today();
    } else {
      rows.value = [];
      showNotification("error", res?.data?.message || "Failed to load report");
    }
  } catch (err) {
    rows.value = [];
    showNotification(
      "error",
      err?.response?.data?.message || err?.message || "Failed to load report"
    );
  } finally {
    loading.value = false;
  }
};

const resetFilters = () => {
  filters.asOfDate = today();
  filters.am = undefined;
  filters.mo = undefined;
  filters.dealer = undefined;
  opts.mo = [];
  opts.dealer = [];
  loadReport();
};

// Exports every row of the current result (all pages), without SL. Numeric SP
// columns are written as Excel numbers so they can be summed / sorted in Excel.
const excelValue = (c, v) => {
  if (v === null || v === undefined || v === "") return "";
  if (c.num && Number.isFinite(Number(v))) return Number(v);
  return v;
};

const exportToExcel = () => {
  if (!rows.value.length) {
    showNotification("warning", "No report data available to export.");
    return;
  }

  try {
    const excelData = rows.value.map((r) => {
      const out = {};
      for (const c of EXCEL_COLUMNS) out[c.label] = excelValue(c, r[c.key]);
      return out;
    });

    const worksheet = XLSX.utils.json_to_sheet(excelData);
    worksheet["!cols"] = EXCEL_COLUMNS.map((c) => ({ wch: c.wch }));
    const workbook = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(workbook, worksheet, "Payment & Due Aging");

    const excelBuffer = XLSX.write(workbook, { bookType: "xlsx", type: "array" });
    const file = new Blob([excelBuffer], {
      type:
        "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet;charset=UTF-8",
    });
    saveAs(file, `Dealer_Payment_Due_Aging_${appliedAsOf.value}.xlsx`);
  } catch (error) {
    showNotification("error", error?.message || "Failed to export report");
  }
};

onMounted(() => {
  loadOptions("am");
  loadReport();
});
</script>

<style scoped>
.report-table th,
.report-table td {
  border-right: 1px solid #e5e7eb;
}
.report-table th:last-child,
.report-table td:last-child {
  border-right: none;
}
</style>
