<template>
  <div class="flex h-screen overflow-hidden bg-slate-50 font-sans text-slate-900 w-full">
    <!-- SIDEBAR -->
    <aside
      class="z-20 hidden w-64 flex-col gap-y-4 border-r border-slate-800 bg-slate-900 text-slate-400 shadow-xl transition-all duration-300 md:flex"
    >
      <div class="flex h-16 items-center border-b border-slate-800 px-6">
        <div class="flex items-center gap-2">
          <div
            class="flex h-8 w-8 items-center justify-center rounded-lg bg-indigo-600 text-lg font-bold text-white"
          >
            M
          </div>
          <h1 class="text-xl font-bold tracking-tight text-white">
            MRS<span class="text-indigo-500">.</span>
          </h1>
        </div>
      </div>

      <nav class="flex-1 space-y-1 overflow-y-auto px-2 py-4">
        <div class="mb-2 px-4 text-xs font-bold uppercase tracking-wider text-slate-600">
          Workspace
        </div>
        <!-- Nav Item using pure Tailwind -->
        <a
          href="#"
          class="group relative flex items-center rounded-md px-4 py-3 text-sm font-medium transition-all duration-200 hover:bg-slate-800/50 hover:text-white before:absolute before:inset-y-0 before:left-0 before:w-[3px] before:bg-indigo-500 before:scale-y-0 before:transition-transform before:duration-200 hover:before:scale-y-100"
        >
          <svg class="mr-3 h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM14 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zM14 16a2 2 0 012-2h2a2 2 0 01-2-2v-2z"
            ></path>
          </svg>
          Dashboard
        </a>
        <div class="mt-4">
          <div
            class="group flex cursor-pointer justify-between px-4 py-2 text-xs font-bold uppercase tracking-wider text-slate-600 hover:text-slate-400"
            @click="dataIntelligenceOpen = !dataIntelligenceOpen"
          >
            Data Intelligence
            <svg
              :class="[
                'h-4 w-4 transform transition-transform duration-200',
                dataIntelligenceOpen ? 'rotate-180' : 'rotate-0',
              ]"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M19 9l-7 7-7-7"
              ></path>
            </svg>
          </div>
          <div v-show="dataIntelligenceOpen" class="mt-1 space-y-1">
            <!-- Nav Items -->
            <RouterLink
              to="/"
              class="group relative flex items-center rounded-md px-4 py-2 text-sm font-medium transition-all duration-200 hover:bg-slate-800/50 hover:text-white before:absolute before:inset-y-0 before:left-0 before:w-[3px] before:bg-indigo-500 before:scale-y-0 before:transition-transform before:duration-200 hover:before:scale-y-100"
              active-class="bg-slate-800/50 text-white before:scale-y-100"
              >Progress</RouterLink
            >
            <RouterLink
              to="/journals"
              class="group relative flex items-center rounded-md px-4 py-2 text-sm font-medium transition-all duration-200 hover:bg-slate-800/50 hover:text-white before:absolute before:inset-y-0 before:left-0 before:w-[3px] before:bg-indigo-500 before:scale-y-0 before:transition-transform before:duration-200 hover:before:scale-y-100"
              active-class="bg-slate-800/50 text-white before:scale-y-100"
              >MUI</RouterLink
            >
            <a
              href="#"
              class="group relative flex items-center rounded-md px-4 py-2 text-sm font-medium transition-all duration-200 hover:bg-slate-800/50 hover:text-white before:absolute before:inset-y-0 before:left-0 before:w-[3px] before:bg-indigo-500 before:scale-y-0 before:transition-transform before:duration-200 hover:before:scale-y-100"
              >Pub/Sub Trend</a
            >
            <a
              href="#"
              class="group relative flex items-center rounded-md px-4 py-2 text-sm font-medium transition-all duration-200 hover:bg-slate-800/50 hover:text-white before:absolute before:inset-y-0 before:left-0 before:w-[3px] before:bg-indigo-500 before:scale-y-0 before:transition-transform before:duration-200 hover:before:scale-y-100"
              >Journal Management</a
            >
            <a
              href="#"
              class="group relative flex items-center rounded-md px-4 py-2 text-sm font-medium transition-all duration-200 hover:bg-slate-800/50 hover:text-white before:absolute before:inset-y-0 before:left-0 before:w-[3px] before:bg-indigo-500 before:scale-y-0 before:transition-transform before:duration-200 hover:before:scale-y-100"
              >Employees</a
            >
            <a
              href="#"
              class="group relative flex items-center rounded-md px-4 py-2 text-sm font-medium transition-all duration-200 hover:bg-slate-800/50 hover:text-white before:absolute before:inset-y-0 before:left-0 before:w-[3px] before:bg-indigo-500 before:scale-y-0 before:transition-transform before:duration-200 hover:before:scale-y-100"
              >Countries/Regions</a
            >
            <a
              href="#"
              class="group relative flex items-center rounded-md px-4 py-2 text-sm font-medium transition-all duration-200 hover:bg-slate-800/50 hover:text-white before:absolute before:inset-y-0 before:left-0 before:w-[3px] before:bg-indigo-500 before:scale-y-0 before:transition-transform before:duration-200 hover:before:scale-y-100"
              >Abnormality</a
            >
          </div>
        </div>
      </nav>

      <div class="border-t border-slate-800 p-4">
        <div class="flex items-center gap-3">
          <img
            src="https://ui-avatars.com/api/?name=Admin+User&background=334155&color=fff"
            alt="Admin"
            class="h-9 w-9 rounded-full border border-slate-600"
          />
          <div class="flex-1">
            <p class="text-sm font-medium text-white">System Admin</p>
            <p class="text-xs text-slate-500">View Profile</p>
          </div>
        </div>
      </div>
    </aside>

    <!-- MAIN CONTENT -->
    <main class="relative flex h-screen flex-1 flex-col overflow-hidden bg-[#F8FAFC]">
      <!-- Header -->
      <header
        class="z-10 flex h-16 shrink-0 items-center justify-between border-b border-slate-200 bg-white px-8 shadow-sm"
      >
        <MBreadcrumb aria-label="Page navigation" class="text-sm">
          <RouterLink to="/" class="text-slate-500 hover:text-slate-900">Dashboard</RouterLink>
          <RouterLink to="/journals" class="text-indigo-600">Progress</RouterLink>
        </MBreadcrumb>

        <div class="flex items-center space-x-4">
          <MInput v-model="searchQuery" outlined placeholder="Search metrics..." />
          <div class="relative">
            <MIconButton icon="notifications" />
            <span
              class="absolute right-0 top-0 h-2 w-2 rounded-full border border-white bg-red-500"
            ></span>
          </div>
        </div>
      </header>

      <!-- Scrollable Canvas -->
      <div class="flex-1 overflow-y-auto scroll-smooth p-4 md:p-8">
        <div class="mx-auto max-w-screen-2xl space-y-8">
          <!-- Controls -->
          <div class="flex flex-col items-start justify-between gap-4 sm:flex-row sm:items-center">
            <div>
              <h2 class="text-2xl font-bold tracking-tight text-slate-900">Overview</h2>
              <p class="mt-1 text-sm text-slate-500">
                Real-time performance metrics and submission tracking.
              </p>
            </div>

            <div
              class="flex items-center gap-2 rounded-lg border border-slate-200 bg-slate-100 p-1"
            >
              <MButton
                v-for="tab in tabs"
                :key="tab.id"
                :variant="activeSections[tab.id] ? 'primary' : 'tertiary'"
                size="sm"
                :class="[
                  'rounded-md px-3 py-1.5 text-xs font-medium transition-all',
                  activeSections[tab.id]
                    ? `border-l-2 ${tab.borderColor} ${tab.textColor} bg-white shadow-sm`
                    : 'bg-transparent text-slate-600 hover:bg-white/50',
                ]"
                @click="toggleSection(tab.id)"
              >
                {{ tab.label }}
              </MButton>
              <div class="mx-2 h-4 w-px bg-slate-300"></div>
              <MDatePicker v-model="selectedDate" placeholderFrom="dd.mm.yyyy" inline />
            </div>
          </div>

          <!-- Metrics Grid -->
          <section
            class="grid grid-flow-dense grid-cols-1 items-start gap-5 sm:grid-cols-2 lg:grid-cols-4 2xl:grid-cols-6"
          >
            <!-- Group 1: Daily -->
            <template v-if="activeSections.daily">
              <MCard
                v-for="metric in dailyMetrics"
                :key="metric.title"
                :class="[
                  'border-l-4',
                  metric.borderColor,
                  'h-full min-h-35 rounded-lg bg-white shadow-sm transition-all hover:shadow-md',
                ]"
                hide-actions
              >
                <template #content>
                  <div class="p-5">
                    <div class="mb-2 flex items-start justify-between">
                      <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">
                        {{ metric.title }}
                      </div>
                      <MTag
                        v-if="metric.change"
                        :state="metric.tagState || 'success'"
                        variant="tonal"
                      >
                        {{ metric.change }}
                      </MTag>
                    </div>

                    <div :class="['text-2xl font-bold', metric.valueColor || 'text-slate-900']">
                      {{ metric.value }}
                    </div>
                    <div class="mt-1 flex items-center gap-1 text-xs text-slate-400">
                      <span :class="['h-1.5 w-1.5 rounded-full', metric.dotColor]"></span>
                      {{ metric.label }}
                    </div>
                  </div>
                </template>
              </MCard>
            </template>

            <!-- Group 2: Weekly -->
            <div v-if="activeSections.weekly" class="col-span-1 sm:col-span-2">
              <MCard
                class="flex h-full flex-col rounded-lg border-l-4 border-indigo-500 bg-white shadow-sm transition-all hover:shadow-md"
                hide-actions
              >
                <template #content>
                  <div
                    class="flex items-center justify-between border-b border-slate-100 bg-indigo-50/30 px-5 py-3"
                  >
                    <div
                      class="flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-indigo-900"
                    >
                      <span class="h-2 w-2 rounded-full bg-indigo-500"></span>
                      Weekly Overview
                    </div>
                    <MTag state="brand" variant="tonal">Current Week</MTag>
                  </div>
                  <div class="grid grid-cols-2 gap-4 divide-x divide-slate-100 p-5">
                    <div class="px-2">
                      <div class="mb-1 text-xs uppercase text-slate-400">Publication</div>
                      <div class="text-2xl font-bold text-slate-900">1,482</div>
                    </div>
                    <div class="px-4">
                      <div class="mb-1 text-xs uppercase text-slate-400">Submission</div>
                      <div class="text-2xl font-bold text-slate-900">3,719</div>
                    </div>
                  </div>
                </template>
              </MCard>
            </div>

            <!-- Group 3: Monthly -->
            <template v-if="activeSections.monthly">
              <!-- Monthly Overview -->
              <div class="col-span-1 sm:col-span-2">
                <MCard
                  class="flex h-full flex-col rounded-lg border-l-4 border-purple-500 bg-white shadow-sm transition-all hover:shadow-md"
                  hide-actions
                >
                  <template #content>
                    <div
                      class="flex items-center justify-between border-b border-slate-100 bg-purple-50/30 px-5 py-3"
                    >
                      <div
                        class="flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-purple-900"
                      >
                        <span class="h-2 w-2 rounded-full bg-purple-500"></span>
                        Monthly Overview
                      </div>
                      <MTag state="brand" variant="tonal">Current Month</MTag>
                    </div>
                    <div class="grid grid-cols-2 gap-4 divide-x divide-slate-100 p-5">
                      <div class="px-2">
                        <div class="mb-1 text-xs uppercase text-slate-400">Publication</div>
                        <div class="text-2xl font-bold text-slate-900">3,715</div>
                      </div>
                      <div class="px-4">
                        <div class="mb-1 text-xs uppercase text-slate-400">Submission</div>
                        <div class="text-2xl font-bold text-slate-900">7,952</div>
                      </div>
                    </div>
                  </template>
                </MCard>
              </div>

              <!-- Yearly Overview -->
              <div class="col-span-1 sm:col-span-2">
                <MCard
                  class="flex h-full flex-col rounded-lg border-l-4 border-slate-400 bg-white shadow-sm transition-all hover:shadow-md"
                  hide-actions
                >
                  <template #content>
                    <div
                      class="flex items-center justify-between border-b border-slate-100 bg-slate-50 px-5 py-3"
                    >
                      <div
                        class="flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-slate-700"
                      >
                        <span class="h-2 w-2 rounded-full bg-slate-400"></span>
                        Yearly Overview
                      </div>
                      <MTag state="neutral" variant="tonal">Current Year</MTag>
                    </div>
                    <div class="grid grid-cols-2 gap-4 divide-x divide-slate-100 p-5">
                      <div class="px-2">
                        <div class="mb-1 text-xs uppercase text-slate-400">Publication</div>
                        <div class="text-2xl font-bold text-slate-900">3,715</div>
                      </div>
                      <div class="px-4">
                        <div class="mb-1 text-xs uppercase text-slate-400">Submission</div>
                        <div class="text-2xl font-bold text-slate-900">7,952</div>
                      </div>
                    </div>
                  </template>
                </MCard>
              </div>

              <!-- Monthly Goal -->
              <div class="col-span-1 sm:col-span-2 lg:col-span-2 2xl:col-span-2">
                <MCard
                  class="relative flex h-full flex-col justify-center overflow-hidden rounded-lg border-l-4 border-red-500 bg-white shadow-sm transition-all hover:shadow-md"
                  hide-actions
                >
                  <template #content>
                    <div class="p-5">
                      <div class="absolute right-0 top-0 p-4 opacity-5">
                        <svg class="h-24 w-24 text-red-500" fill="currentColor" viewBox="0 0 20 20">
                          <path
                            fill-rule="evenodd"
                            d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                            clip-rule="evenodd"
                          ></path>
                        </svg>
                      </div>
                      <div class="relative z-10 mb-2 flex items-start justify-between">
                        <div class="text-xs font-bold uppercase tracking-wider text-red-500">
                          Monthly Goal
                        </div>
                        <MTag state="error" variant="tonal">Target</MTag>
                      </div>
                      <div class="relative z-10">
                        <div class="text-3xl font-bold text-red-500">16.96%</div>
                        <div class="mt-2 h-1.5 w-full rounded-full bg-slate-100">
                          <div class="h-1.5 rounded-full bg-red-500" style="width: 16.96%"></div>
                        </div>
                      </div>
                    </div>
                  </template>
                </MCard>
              </div>
            </template>
          </section>

          <!-- SECTION: Trend Charts -->
          <section class="mt-8 pb-12">
            <div class="mb-6 flex items-center gap-3">
              <span class="h-2 w-2 rounded-full bg-slate-800"></span>
              <h3 class="text-lg font-bold tracking-tight text-slate-800">Trend Analysis</h3>
            </div>

            <div class="grid grid-cols-1 gap-8 xl:grid-cols-2">
              <!-- Bar Chart -->
              <MCard
                class="flex h-full flex-col rounded-lg border border-slate-200 bg-white shadow-sm transition-all hover:shadow-md"
                hide-actions
              >
                <template #content>
                  <div class="flex h-full flex-col p-6">
                    <div class="mb-6 flex items-center justify-between">
                      <h4 class="text-sm font-bold uppercase tracking-wider text-slate-500">
                        Submission Volume
                      </h4>
                      <div class="flex gap-2">
                        <MTooltip content="Total">
                          <span class="h-2.5 w-2.5 cursor-pointer rounded-full bg-blue-500"></span>
                        </MTooltip>
                        <MTooltip content="In Review">
                          <span
                            class="h-2.5 w-2.5 cursor-pointer rounded-full bg-orange-500"
                          ></span>
                        </MTooltip>
                      </div>
                    </div>
                    <div class="relative w-full flex-1 min-h-[320px]">
                      <canvas ref="barChartRef"></canvas>
                    </div>
                  </div>
                </template>
              </MCard>
              <!-- Line Chart -->
              <MCard
                class="flex h-full flex-col rounded-lg border border-slate-200 bg-white shadow-sm transition-all hover:shadow-md"
                hide-actions
              >
                <template #content>
                  <div class="flex h-full flex-col p-6">
                    <div class="mb-6 flex items-center justify-between">
                      <h4 class="text-sm font-bold uppercase tracking-wider text-slate-500">
                        Acceptance Trends
                      </h4>
                      <MTag state="neutral" variant="tonal">Last 5 Weeks</MTag>
                    </div>
                    <div class="relative w-full flex-1 min-h-[320px]">
                      <canvas ref="lineChartRef"></canvas>
                    </div>
                  </div>
                </template>
              </MCard>
            </div>
          </section>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue'
import Chart from 'chart.js/auto'
import {
  MCard,
  MButton,
  MTag,
  MTooltip,
  MIconButton,
  MInput,
  MBreadcrumb,
  MDatePicker,
} from '@mdpi-ui/design-system'

// --- State ---
const activeSections = reactive({
  daily: true,
  weekly: false,
  monthly: false,
})
const selectedDate = ref(new Date(2026, 0, 7)) // January 7, 2026
const searchQuery = ref('')
const dataIntelligenceOpen = ref(true)
const barChartRef = ref<HTMLCanvasElement | null>(null)
const lineChartRef = ref<HTMLCanvasElement | null>(null)

// --- Tab Configuration ---
const tabs: {
  id: 'daily' | 'weekly' | 'monthly'
  label: string
  borderColor: string
  textColor: string
}[] = [
  { id: 'daily', label: 'Daily', borderColor: 'border-blue-500', textColor: 'text-blue-700' },
  { id: 'weekly', label: 'Weekly', borderColor: 'border-indigo-500', textColor: 'text-indigo-700' },
  {
    id: 'monthly',
    label: 'Monthly',
    borderColor: 'border-purple-500',
    textColor: 'text-purple-700',
  },
]

// --- Daily Metrics Data ---
const dailyMetrics = [
  {
    title: 'Daily Pub',
    value: '0',
    change: '+0%',
    tagState: 'success' as const,
    label: 'Publication',
    borderColor: 'border-blue-500',
    dotColor: 'bg-blue-400',
  },
  {
    title: 'Daily Sub',
    value: '44',
    change: '+12%',
    tagState: 'success' as const,
    label: 'Submission',
    borderColor: 'border-blue-500',
    dotColor: 'bg-indigo-400',
  },
  {
    title: 'Daily Rate',
    value: '0.00%',
    change: undefined,
    tagState: 'neutral' as const,
    label: 'Waiver Rate',
    borderColor: 'border-red-400',
    dotColor: 'bg-red-400',
    valueColor: 'text-red-500',
  },
  {
    title: 'Daily Ops',
    value: '0',
    change: undefined,
    tagState: 'neutral' as const,
    label: 'Free Articles',
    borderColor: 'border-blue-500',
    dotColor: 'bg-slate-400',
  },
]

// --- Methods ---
const toggleSection = (section: string) => {
  if (section === 'daily' || section === 'weekly' || section === 'monthly') {
    activeSections[section] = !activeSections[section]
  }
}

// --- Lifecycle ---
onMounted(() => {
  Chart.defaults.font.family = 'Inter'
  Chart.defaults.color = '#64748B'
  Chart.defaults.scale.grid.color = '#F1F5F9'

  // Bar Chart
  if (barChartRef.value) {
    new Chart(barChartRef.value, {
      type: 'bar',
      data: {
        labels: ['2025-50W', '2025-51W', '2025-52W', '2026-01W', '2026-02W'],
        datasets: [
          {
            label: 'Total',
            data: [12515, 13166, 11166, 11402, 3675],
            backgroundColor: '#3B82F6',
            borderRadius: 4,
            barPercentage: 0.6,
          },
          {
            label: 'In Review',
            data: [5091, 5225, 4877, 4501, 1482],
            backgroundColor: '#F97316',
            borderRadius: 4,
            barPercentage: 0.6,
          },
          {
            label: 'Accepted',
            data: [6019, 5856, 5411, 4690, 1740],
            backgroundColor: '#10B981',
            borderRadius: 4,
            barPercentage: 0.6,
          },
          {
            label: 'Rejected',
            data: [1048, 988, 916, 775, 366],
            backgroundColor: '#8B5CF6',
            borderRadius: 4,
            barPercentage: 0.6,
          },
        ],
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: { legend: { display: false } },
        scales: {
          y: { beginAtZero: true, border: { display: false } },
          x: { grid: { display: false }, border: { display: false } },
        },
      },
    })
  }

  // Line Chart
  if (lineChartRef.value) {
    new Chart(lineChartRef.value, {
      type: 'line',
      data: {
        labels: ['2025-50W', '2025-51W', '2025-52W', '2026-01W', '2026-02W'],
        datasets: [
          {
            label: 'Acceptance Rate',
            data: [58.1, 56.7, 56.5, 54.8, 58.6],
            borderColor: '#10B981',
            backgroundColor: '#10B981',
            borderWidth: 2,
            tension: 0.3,
            pointRadius: 4,
          },
          {
            label: 'Rejection Rate',
            data: [49.3, 48.5, 47.5, 49.9, 53.4],
            borderColor: '#3B82F6',
            backgroundColor: '#3B82F6',
            borderWidth: 2,
            tension: 0.3,
            pointRadius: 4,
          },
          {
            label: 'Trend Index',
            data: [40.7, 41.5, 41.1, 42.8, 40.1],
            borderColor: '#F97316',
            backgroundColor: '#F97316',
            borderWidth: 2,
            tension: 0.3,
            pointRadius: 4,
          },
        ],
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: { legend: { display: false } },
        scales: {
          y: { min: 30, max: 70, border: { display: false } },
          x: { grid: { display: false }, border: { display: false } },
        },
      },
    })
  }
})
</script>
