<template>
  <div class="space-y-6">
    <!-- Section Header -->
    <div>
      <h1 class="text-3xl font-bold text-gray-900">Sales Analytics</h1>
      <p class="text-gray-500 text-lg">
        Monitor property sales and purchase trends
      </p>
    </div>

    <!-- Key Metrics Cards Grid -->
    <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
      <!-- Card 1: Total Sales -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Total Sales</h3>
        <div class="text-3xl font-bold text-gray-900">359</div>
        <p class="text-xs text-green-600">+18.2% from last month</p>
      </div>

      <!-- Card 2: Sales Revenue -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Sales Revenue</h3>
        <div class="text-3xl font-bold text-gray-900">$4.2M</div>
        <p class="text-xs text-green-600">+22.5% from last month</p>
      </div>

      <!-- Card 3: Avg Sale Price -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Avg Sale Price</h3>
        <div class="text-3xl font-bold text-gray-900">$185k</div>
        <p class="text-xs text-red-600">-2.1% from last month</p>
      </div>

      <!-- Card 4: Time to Sale -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Time to Sale</h3>
        <div class="text-3xl font-bold text-gray-900">42 days</div>
        <p class="text-xs text-green-600">-8 days from last month</p>
      </div>
    </div>

    <!-- Sales Performance Chart Card -->
    <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
      <h3 class="text-xl font-semibold text-gray-900 mb-4">
        Sales Performance
      </h3>
      <ClientOnly>
        <VueApexCharts
          type="line"
          height="400"
          :options="salesPerformanceChartOptions"
          :series="salesPerformanceSeries"
        ></VueApexCharts>
      </ClientOnly>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";
import VueApexCharts from "vue3-apexcharts";

// Data for sales performance chart
const salesData = [
  { month: "Jan", sales: 45, revenue: 2400000 },
  { month: "Feb", sales: 52, revenue: 2800000 },
  { month: "Mar", sales: 38, revenue: 2100000 },
  { month: "Apr", sales: 67, revenue: 3200000 },
  { month: "May", sales: 73, revenue: 3800000 },
  { month: "Jun", sales: 84, revenue: 4200000 },
];

// ApexCharts Configuration for Sales Performance Line Chart
const salesPerformanceChartOptions = computed(() => ({
  chart: {
    type: "line",
    toolbar: { show: false }, // Hide toolbar
    zoom: { enabled: false },
  },
  stroke: {
    curve: "smooth", // Smooth line curve
    width: 3, // Line thickness
    colors: ["#8A2BE2"], // Line color (purple from image)
  },
  markers: {
    size: 5, // Marker size
    colors: ["#FFFFFF"], // Marker fill color (white for hollow look)
    strokeColors: ["#8A2BE2"], // Marker border color (purple)
    strokeWidth: 2, // Marker border thickness
    fillOpacity: 1,
    discrete: [],
    shape: "circle",
    radius: 2,
    hover: { sizeOffset: 3 },
  },
  xaxis: {
    categories: salesData.map((d) => d.month), // Months as categories (Jan, Feb, etc.)
    labels: {
      style: {
        colors: "#6B7280", // text-gray-500 equivalent for x-axis labels
      },
    },
    axisBorder: {
      show: true, // Show x-axis line
      color: "#E5E7EB", // Color of the axis line (light gray)
      height: 1,
    },
    axisTicks: {
      show: true, // Show x-axis ticks
      color: "#E5E7EB", // Color of the axis ticks (light gray)
      height: 4,
    },
  },
  yaxis: {
    labels: {
      style: {
        colors: "#6B7280", // text-gray-500 equivalent for y-axis labels
      },
    },
    min: 0,
    max: 100, // Max value on y-axis (from image)
    tickAmount: 4, // Number of ticks
    axisBorder: {
      show: true, // Show y-axis line
      color: "#E5E7EB", // Color of the axis line (light gray)
      width: 1,
    },
    axisTicks: {
      show: true, // Show y-axis ticks
      color: "#E5E7EB", // Color of the axis ticks (light gray)
      width: 4,
    },
  },
  grid: {
    show: true,
    borderColor: "#E5E7EB", // border-gray-200 equivalent for grid lines
    strokeDashArray: 3, // Dashed grid lines
    position: "back",
    xaxis: {
      lines: {
        show: false, // No vertical grid lines
      },
    },
    yaxis: {
      lines: {
        show: true, // Show horizontal grid lines
      },
    },
  },
  tooltip: {
    enabled: true, // Enable tooltip
    theme: "light", // Consistent light theme for tooltip
    style: {
      fontSize: "12px", // Smaller font size for tooltip content
      fontFamily: "inherit",
      fontWeight: "normal",
    },
    x: {
      show: true, // Show the X-axis (month) label
      formatter: function (val, opts) {
        // <-- IMPORTANT: Custom formatter to ensure month string
        return salesData[opts.dataPointIndex].month;
      },
    },
    y: {
      formatter: function (val: number, opts: any) {
        const seriesName = opts.w.config.series[opts.seriesIndex].name;
        const seriesColor = opts.w.config.colors[opts.seriesIndex];
        return `<span style="color: ${seriesColor};">${seriesName}: ${val.toLocaleString()}</span>`;
      },
      title: {
        formatter: (seriesName) => "",
      },
    },
    marker: {
      show: false,
    },
  },
  legend: {
    show: false, // Hide legend
  },
  colors: ["#8A2BE2"], // Primary color for the line chart
}));

// Series data for the Sales Performance Line Chart
const salesPerformanceSeries = computed(() => [
  {
    name: "Sales Count",
    data: salesData.map((d) => d.sales),
  },
]);
</script>

<style scoped>
/*
  With Tailwind CSS, this <style> block will likely remain empty
  or contain minimal custom CSS if Tailwind utilities don't cover a
  very specific design detail. The 'scoped' attribute keeps styles local.
*/
</style>
