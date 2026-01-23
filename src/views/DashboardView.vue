<script setup lang="ts">
import Chart from 'chart.js/auto'
import { onMounted, reactive, ref } from 'vue'

// --- State ---
const activeSections = reactive({
  daily: true,
  weekly: false,
  monthly: false,
})
const dataIntelligenceOpen = ref(true)
const selectedDate = ref('2026-01-07')

// --- Chart References ---
const barChartRef = ref<HTMLCanvasElement | null>(null)
const lineChartRef = ref<HTMLCanvasElement | null>(null)

// --- Methods ---
const toggleSection = (section: string) => {
  if (section === 'daily' || section === 'weekly' || section === 'monthly') {
    activeSections[section] = !activeSections[section]
  }
}

// --- Lifecycle ---
onMounted(() => {
  // Global Chart Defaults
  Chart.defaults.font.family = 'Inter'
  Chart.defaults.color = '#64748B'
  Chart.defaults.scale.grid.color = '#F1F5F9'

  // 1. Bar Chart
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

  // 2. Line Chart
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
        <!-- Optimized Nav Item using pure Tailwind -->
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
        class="z-10 flex h-16 flex-shrink-0 items-center justify-between border-b border-slate-200 bg-white px-8 shadow-sm"
      >
        <div class="flex items-center text-sm text-slate-500">
          <span class="cursor-pointer transition-colors hover:text-slate-900">Dashboard</span>
          <span class="mx-2 text-slate-300">/</span>
          <span class="rounded bg-indigo-50 px-2 py-0.5 font-semibold text-indigo-600"
            >Progress</span
          >
        </div>
        <div class="flex items-center space-x-4">
          <div class="relative hidden sm:block">
            <input
              type="text"
              placeholder="Search metrics..."
              class="w-64 rounded-full border border-transparent bg-slate-100 py-2 pl-9 pr-4 text-sm transition-all focus:border-indigo-200 focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
            <svg
              class="absolute left-3 top-2.5 h-4 w-4 text-slate-400"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
              ></path>
            </svg>
          </div>
          <button class="relative p-2 text-slate-400 transition-colors hover:text-indigo-600">
            <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"
              ></path>
            </svg>
            <span
              class="absolute right-1.5 top-1.5 h-2 w-2 rounded-full border border-white bg-red-500"
            ></span>
          </button>
        </div>
      </header>

      <!-- Scrollable Canvas -->
      <div class="flex-1 overflow-y-auto scroll-smooth p-4 md:p-8" id="main-scroll">
        <div class="mx-auto max-w-screen-2xl space-y-8">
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
              <button
                @click="toggleSection('daily')"
                :class="[
                  'rounded-md px-3 py-1.5 text-xs font-medium transition-all duration-200',
                  activeSections.daily
                    ? 'bg-white shadow-sm border-l-2 border-blue-500 text-blue-700'
                    : 'bg-transparent text-slate-600 hover:bg-white/50 hover:text-slate-800',
                ]"
              >
                Daily
              </button>
              <button
                @click="toggleSection('weekly')"
                :class="[
                  'rounded-md px-3 py-1.5 text-xs font-medium transition-all duration-200',
                  activeSections.weekly
                    ? 'bg-white shadow-sm border-l-2 border-indigo-500 text-indigo-700'
                    : 'bg-transparent text-slate-600 hover:bg-white/50 hover:text-slate-800',
                ]"
              >
                Weekly
              </button>
              <button
                @click="toggleSection('monthly')"
                :class="[
                  'rounded-md px-3 py-1.5 text-xs font-medium transition-all duration-200',
                  activeSections.monthly
                    ? 'bg-white shadow-sm border-l-2 border-purple-500 text-purple-700'
                    : 'bg-transparent text-slate-600 hover:bg-white/50 hover:text-slate-800',
                ]"
              >
                Monthly
              </button>
              <div class="mx-2 h-4 w-px bg-slate-300"></div>
              <input
                type="date"
                v-model="selectedDate"
                class="cursor-pointer border-none bg-transparent text-sm font-medium text-slate-600 outline-none focus:ring-0"
              />
            </div>
          </div>

          <!-- Metrics Grid -->
          <!-- Removed min-h-[280px] as requested. Layout shift is expected if row count changes. -->
          <section
            class="grid grid-flow-dense grid-cols-1 items-start gap-5 sm:grid-cols-2 lg:grid-cols-4 2xl:grid-cols-6"
          >
            <!-- Group 1: Daily -->
            <div
              v-show="activeSections.daily"
              class="contents transition-all duration-300 ease-in-out"
            >
              <div
                class="h-full min-h-35 rounded-lg border-l-4 border-blue-500 bg-white p-5 shadow-sm transition-all hover:shadow-md"
              >
                <div class="mb-2 flex items-start justify-between">
                  <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">
                    Daily Pub
                  </div>
                  <span
                    class="rounded bg-green-50 px-1.5 py-0.5 text-[10px] font-medium text-green-700"
                    >+0%</span
                  >
                </div>
                <div class="text-2xl font-bold text-slate-900">0</div>
                <div class="mt-1 flex items-center gap-1 text-xs text-slate-400">
                  <span class="h-1.5 w-1.5 rounded-full bg-blue-400"></span> Publication
                </div>
              </div>
              <div
                class="h-full min-h-35 rounded-lg border-l-4 border-blue-500 bg-white p-5 shadow-sm transition-all hover:shadow-md"
              >
                <div class="mb-2 flex items-start justify-between">
                  <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">
                    Daily Sub
                  </div>
                  <span
                    class="rounded bg-green-50 px-1.5 py-0.5 text-[10px] font-medium text-green-700"
                    >+12%</span
                  >
                </div>
                <div class="text-2xl font-bold text-slate-900">44</div>
                <div class="mt-1 flex items-center gap-1 text-xs text-slate-400">
                  <span class="h-1.5 w-1.5 rounded-full bg-indigo-400"></span> Submission
                </div>
              </div>
              <div
                class="h-full min-h-35 rounded-lg border-l-4 border-red-400 bg-white p-5 shadow-sm transition-all hover:shadow-md"
              >
                <div class="mb-2 flex items-start justify-between">
                  <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">
                    Daily Rate
                  </div>
                </div>
                <div class="text-2xl font-bold text-red-500">0.00%</div>
                <div class="mt-1 flex items-center gap-1 text-xs text-slate-400">
                  <span class="h-1.5 w-1.5 rounded-full bg-red-400"></span> Waiver Rate
                </div>
              </div>
              <div
                class="h-full min-h-35 rounded-lg border-l-4 border-blue-500 bg-white p-5 shadow-sm transition-all hover:shadow-md"
              >
                <div class="mb-2 flex items-start justify-between">
                  <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">
                    Daily Ops
                  </div>
                </div>
                <div class="text-2xl font-bold text-slate-900">0</div>
                <div class="mt-1 flex items-center gap-1 text-xs text-slate-400">
                  <span class="h-1.5 w-1.5 rounded-full bg-slate-400"></span> Free Articles
                </div>
              </div>
            </div>

            <!-- Group 2: Weekly -->
            <div
              v-show="activeSections.weekly"
              class="col-span-1 transition-all duration-300 ease-in-out sm:col-span-2"
            >
              <div
                class="bg-white rounded-lg border-l-4 border-indigo-500 shadow-sm hover:shadow-md transition-all h-full min-h-35 flex flex-col"
              >
                <div
                  class="px-5 py-3 border-b border-slate-100 flex justify-between items-center bg-indigo-50/30"
                >
                  <div
                    class="text-indigo-900 text-xs font-bold uppercase tracking-wider flex items-center gap-2"
                  >
                    <span class="w-2 h-2 rounded-full bg-indigo-500"></span> Weekly Overview
                  </div>
                  <span class="text-[10px] font-medium text-indigo-400">Current Week</span>
                </div>
                <div class="p-5 grid grid-cols-2 gap-4 divide-x divide-slate-100">
                  <div class="px-2">
                    <div class="text-xs text-slate-400 uppercase mb-1">Publication</div>
                    <div class="text-2xl font-bold text-slate-900">1,482</div>
                  </div>
                  <div class="px-4">
                    <div class="text-xs text-slate-400 uppercase mb-1">Submission</div>
                    <div class="text-2xl font-bold text-slate-900">3,719</div>
                  </div>
                </div>
              </div>
            </div>

            <div
              v-show="activeSections.monthly"
              class="contents transition-all duration-300 ease-in-out"
            >
              <div class="col-span-1 sm:col-span-2">
                <div
                  class="bg-white rounded-lg border-l-4 border-purple-500 shadow-sm hover:shadow-md transition-all h-full min-h-35 flex flex-col"
                >
                  <div
                    class="px-5 py-3 border-b border-slate-100 flex justify-between items-center bg-purple-50/30"
                  >
                    <div
                      class="text-purple-900 text-xs font-bold uppercase tracking-wider flex items-center gap-2"
                    >
                      <span class="w-2 h-2 rounded-full bg-purple-500"></span> Monthly Overview
                    </div>
                    <span class="text-[10px] font-medium text-purple-400">Current Month</span>
                  </div>
                  <div class="p-5 grid grid-cols-2 gap-4 divide-x divide-slate-100">
                    <div class="px-2">
                      <div class="text-xs text-slate-400 uppercase mb-1">Publication</div>
                      <div class="text-2xl font-bold text-slate-900">3,715</div>
                    </div>
                    <div class="px-4">
                      <div class="text-xs text-slate-400 uppercase mb-1">Submission</div>
                      <div class="text-2xl font-bold text-slate-900">7,952</div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="col-span-1 sm:col-span-2">
                <div
                  class="bg-white rounded-lg border-l-4 border-slate-400 shadow-sm hover:shadow-md transition-all h-full min-h-35 flex flex-col"
                >
                  <div
                    class="px-5 py-3 border-b border-slate-100 flex justify-between items-center bg-slate-50"
                  >
                    <div
                      class="text-slate-700 text-xs font-bold uppercase tracking-wider flex items-center gap-2"
                    >
                      <span class="w-2 h-2 rounded-full bg-slate-400"></span> Yearly Overview
                    </div>
                    <span class="text-[10px] font-medium text-slate-400">Current Year</span>
                  </div>
                  <div class="p-5 grid grid-cols-2 gap-4 divide-x divide-slate-100">
                    <div class="px-2">
                      <div class="text-xs text-slate-400 uppercase mb-1">Publication</div>
                      <div class="text-2xl font-bold text-slate-900">3,715</div>
                    </div>
                    <div class="px-4">
                      <div class="text-xs text-slate-400 uppercase mb-1">Submission</div>
                      <div class="text-2xl font-bold text-slate-900">7,952</div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="col-span-1 sm:col-span-2 lg:col-span-2 2xl:col-span-2">
                <div
                  class="bg-white p-5 rounded-lg border-l-4 border-red-500 shadow-sm hover:shadow-md transition-all h-full min-h-35 flex flex-col justify-center relative overflow-hidden"
                >
                  <div class="absolute top-0 right-0 p-4 opacity-5">
                    <svg class="w-24 h-24 text-red-500" fill="currentColor" viewBox="0 0 20 20">
                      <path
                        fill-rule="evenodd"
                        d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                        clip-rule="evenodd"
                      ></path>
                    </svg>
                  </div>
                  <div class="flex justify-between items-start mb-2 relative z-10">
                    <div class="text-red-500 text-xs font-bold uppercase tracking-wider">
                      Monthly Goal
                    </div>
                    <span
                      class="text-[10px] font-bold text-red-400 bg-red-50 px-2 py-0.5 rounded-full"
                      >Target</span
                    >
                  </div>
                  <div class="relative z-10">
                    <div class="text-3xl font-bold text-red-500">16.96%</div>
                    <div class="w-full bg-slate-100 rounded-full h-1.5 mt-2">
                      <div class="bg-red-500 h-1.5 rounded-full" style="width: 16.96%"></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </section>

          <!-- SECTION: Trend Charts -->
          <section class="pb-12 mt-8">
            <div class="mb-6 flex items-center gap-3">
              <span class="h-2 w-2 rounded-full bg-slate-800"></span>
              <h3 class="text-lg font-bold tracking-tight text-slate-800">Trend Analysis</h3>
            </div>
            <div class="grid grid-cols-1 gap-8 xl:grid-cols-2">
              <div
                class="flex h-full flex-col rounded-xl border border-slate-200 bg-white p-6 shadow-sm"
              >
                <div class="mb-6 flex items-center justify-between">
                  <h4 class="text-sm font-bold uppercase tracking-wider text-slate-500">
                    Submission Volume
                  </h4>
                  <div class="flex gap-2">
                    <span class="h-2.5 w-2.5 rounded-full bg-blue-500" title="Total"></span>
                    <span class="h-2.5 w-2.5 rounded-full bg-orange-500" title="In Review"></span>
                  </div>
                </div>
                <div class="relative w-full flex-1 min-h-[320px]">
                  <canvas ref="barChartRef"></canvas>
                </div>
              </div>
              <div
                class="flex h-full flex-col rounded-xl border border-slate-200 bg-white p-6 shadow-sm"
              >
                <div class="mb-6 flex items-center justify-between">
                  <h4 class="text-sm font-bold uppercase tracking-wider text-slate-500">
                    Acceptance Trends
                  </h4>
                  <span class="text-xs text-slate-400">Last 5 Weeks</span>
                </div>
                <div class="relative w-full flex-1 min-h-[320px]">
                  <canvas ref="lineChartRef"></canvas>
                </div>
              </div>
            </div>
          </section>
        </div>
      </div>
    </main>
  </div>
</template>
