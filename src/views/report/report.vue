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
        class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 xl:grid-cols-8 gap-3 bg-white rounded-lg mb-4"
      >
        <div>
          <label class="block text-sm font-medium text-gray-600 mb-1">From Date</label>
          <a-date-picker
            v-model:value="filters.fromDate"
            class="w-full"
            placeholder="From"
            value-format="YYYY-MM-DD"
            :allow-clear="false"
          />
        </div>
        <div>
          <label class="block text-sm font-medium text-gray-600 mb-1">To Date</label>
          <a-date-picker
            v-model:value="filters.toDate"
            class="w-full"
            placeholder="To"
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
            :options="f.options"
            :placeholder="f.placeholder"
            :disabled="f.disabled"
            :loading="f.loading"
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
                :key="r['Serial']"
                class="border-b border-gray-100 hover:bg-gray-50"
              >
                <td
                  v-for="c in COLUMNS"
                  :key="c.key"
                  class="py-2 px-3 whitespace-nowrap"
                  :class="alignClass(c)"
                >
                  {{ spText(cellValue(c, r[c.key])) }}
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

// Columns of dbo.sp_Rpt_SecondarySales, in SP order. `key` = SP column name.
// `num` = exported to Excel as a number. `excel: false` = shown on screen only.
const COLUMNS = [
  { key: "Serial", label: "SL", align: "center", excel: false },
  { key: "AM Name", label: "AM Name", wch: 22 },
  { key: "MO Name", label: "MO Name", wch: 22 },
  { key: "Dealer Name", label: "Dealer Name", wch: 30 },
  { key: "Dealer Code", label: "Dealer Code", wch: 13 },
  { key: "LA ID", label: "LA ID", wch: 10 },
  { key: "LA Name", label: "LA Name", wch: 25 },
  { key: "Buying Date", label: "Buying Date", wch: 13 },
  { key: "Product Code", label: "Product Code", wch: 14 },
  { key: "Product Name", label: "Product Name", wch: 30 },
  { key: "Purchase Quantity", label: "Purchase Quantity", align: "right", num: true, wch: 17 },
  { key: "Bonus Quantity", label: "Bonus Quantity", align: "right", num: true, wch: 15 },
  { key: "Total Quantity", label: "Total Quantity", align: "right", num: true, wch: 15 },
  { key: "Price / Sales Amount", label: "Price / Sales Amount (Tk)", align: "right", num: true, wch: 24 },
  { key: "Discount", label: "Discount (Tk)", align: "right", num: true, wch: 14 },
  { key: "Payment", label: "Payment (Tk)", align: "right", num: true, wch: 14 },
  { key: "Due", label: "Due (Tk)", align: "right", num: true, wch: 14 },
  { key: "Updated Date", label: "Updated Date", dateOnly: true, wch: 13 },
];
const EXCEL_COLUMNS = COLUMNS.filter((c) => c.excel !== false);

const alignClass = (c) =>
  c.align === "right" ? "text-right" : c.align === "center" ? "text-center" : "text-left";

// Default range: first day of the current month to today.
const pad = (n) => String(n).padStart(2, "0");
const ymd = (d) => `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;
const monthStart = () => {
  const d = new Date();
  return ymd(new Date(d.getFullYear(), d.getMonth(), 1));
};
const today = () => ymd(new Date());

const filters = reactive({
  fromDate: monthStart(),
  toDate: today(),
  am: undefined,
  mo: undefined,
  dealer: undefined,
  la: undefined,
  product: undefined,
});
// Range of the rows currently shown (used in the export file name).
const applied = reactive({ fromDate: null, toDate: null });

const rows = ref([]);
const loading = ref(false);
const currentPage = ref(1);
const pageSize = ref(20);

// SP values are shown exactly as returned; NULL / empty shows "-".
const spText = (v) => (v === null || v === undefined || v === "" ? "-" : v);

// `dateOnly` columns keep just the date part ("2026-11-10 10:30:27.497" → "2026-11-10").
const cellValue = (c, v) => (c.dateOnly && v ? String(v).slice(0, 10) : v);

// ---------------- Dropdowns (sp_GeneticsDashboard_Filters) ----------------
// Cascade: AM → MO → Dealer → LA (each needs its parent picked). Product is independent.
const opts = reactive({ am: [], mo: [], dealer: [], la: [], product: [] });
const optLoading = reactive({ am: false, mo: false, dealer: false, la: false, product: false });

const FILTER_SP = {
  am: { type: "AM", row: (r) => ({ value: r.AM, label: r.AMName }) },
  mo: { type: "MO", row: (r) => ({ value: r.MO, label: r.MOName }) },
  dealer: {
    type: "DEALER",
    row: (r) => ({ value: r.DealerCode, label: `${r.DealerName} (${r.DealerCode})` }),
  },
  la: {
    type: "LA",
    row: (r) => ({ value: String(r.LAID), label: r.MobileNo ? `${r.LA} · ${r.MobileNo}` : r.LA }),
  },
  product: {
    type: "PRODUCT",
    row: (r) => ({ value: r.ProductCode, label: `${r.ProductName} (${r.ProductCode})` }),
  },
};

const filterFields = () => [
  { key: "am", label: "AM", placeholder: "All AMs", disabled: false, options: opts.am, loading: optLoading.am },
  {
    key: "mo",
    label: "MO",
    placeholder: filters.am ? "All MOs" : "Select AM first",
    disabled: !filters.am,
    options: opts.mo,
    loading: optLoading.mo,
  },
  {
    key: "dealer",
    label: "Dealer",
    placeholder: filters.mo ? "All Dealers" : "Select MO first",
    disabled: !filters.mo,
    options: opts.dealer,
    loading: optLoading.dealer,
  },
  {
    key: "la",
    label: "LA",
    placeholder: filters.dealer ? "All LAs" : "Select Dealer first",
    disabled: !filters.dealer,
    options: opts.la,
    loading: optLoading.la,
  },
  {
    key: "product",
    label: "Product",
    placeholder: "All Products",
    disabled: false,
    options: opts.product,
    loading: optLoading.product,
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
      {
        type,
        am: filters.am || null,
        mo: filters.mo || null,
        dealer_code: filters.dealer || null,
      },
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
const CHILDREN = { am: ["mo", "dealer", "la"], mo: ["dealer", "la"], dealer: ["la"] };
const NEXT_LEVEL = { am: "mo", mo: "dealer", dealer: "la" };
const onFilterChange = (key) => {
  for (const child of CHILDREN[key] ?? []) {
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
  if (!filters.fromDate || !filters.toDate) {
    showNotification("warning", "Please select From Date and To Date.");
    return;
  }
  if (filters.fromDate > filters.toDate) {
    showNotification("warning", "From Date cannot be after To Date.");
    return;
  }

  loading.value = true;
  currentPage.value = 1;
  try {
    const res = await axios.post(
      `${apiBase}/rpt_secondary_sales`,
      {
        from_date: filters.fromDate,
        to_date: filters.toDate,
        am: filters.am || null,
        mo: filters.mo || null,
        dealer_code: filters.dealer || null,
        laid: filters.la ? Number(filters.la) : null,
        product_code: filters.product || null,
      },
      getTokenConfig()
    );
    if (res?.data?.status === 1) {
      rows.value = Array.isArray(res.data.data) ? res.data.data : [];
      applied.fromDate = filters.fromDate;
      applied.toDate = filters.toDate;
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
  filters.fromDate = monthStart();
  filters.toDate = today();
  filters.am = undefined;
  filters.mo = undefined;
  filters.dealer = undefined;
  filters.la = undefined;
  filters.product = undefined;
  opts.mo = [];
  opts.dealer = [];
  opts.la = [];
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
      for (const c of EXCEL_COLUMNS) out[c.label] = excelValue(c, cellValue(c, r[c.key]));
      return out;
    });

    const worksheet = XLSX.utils.json_to_sheet(excelData);
    worksheet["!cols"] = EXCEL_COLUMNS.map((c) => ({ wch: c.wch }));
    const workbook = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(workbook, worksheet, "Dealer Wise LA Sales");

    const excelBuffer = XLSX.write(workbook, { bookType: "xlsx", type: "array" });
    const file = new Blob([excelBuffer], {
      type:
        "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet;charset=UTF-8",
    });
    saveAs(file, `Dealer_Wise_LA_Sales_${applied.fromDate}_to_${applied.toDate}.xlsx`);
  } catch (error) {
    showNotification("error", error?.message || "Failed to export report");
  }
};

onMounted(() => {
  loadOptions("am");
  loadOptions("product");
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
