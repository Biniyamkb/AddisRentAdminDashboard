<template>
  <div class="space-y-6">
    <!-- Section Header -->
    <div>
      <h1 class="text-3xl font-bold text-gray-900">Rental Analytics</h1>
      <p class="text-gray-500 text-lg">Track rental performance and trends</p>
    </div>

    <!-- Key Metrics Cards Grid -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
      <!-- Card 1: Monthly Rentals -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Monthly Rentals</h3>
        <div class="text-3xl font-bold text-gray-900">2,400</div>
        <p class="text-xs text-green-600">+15.3% from last month</p>
      </div>

      <!-- Card 2: Average Rent -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Average Rent</h3>
        <div class="text-3xl font-bold text-gray-900">$1,250</div>
        <p class="text-xs text-green-600">+2.1% from last month</p>
      </div>

      <!-- Card 3: Occupancy Rate -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Occupancy Rate</h3>
        <div class="text-3xl font-bold text-gray-900">94.2%</div>
        <p class="text-xs text-green-600">+1.8% from last month</p>
      </div>
    </div>

    <!-- Rental Trends Chart Card -->
    <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
      <h3 class="text-xl font-semibold text-gray-900 mb-4">Rental Trends</h3>
      <ClientOnly>
        <VueApexCharts
          type="bar"
          height="400"
          :options="rentalTrendsChartOptions"
          :series="rentalTrendsSeries"
        ></VueApexCharts>
      </ClientOnly>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";
import VueApexCharts from "vue3-apexcharts";

// Data for rental trends chart
const rentalData = [
  { month: "Jan", rentals: 1200, revenue: 45000 },
  { month: "Feb", rentals: 1400, revenue: 52000 },
  { month: "Mar", rentals: 1600, revenue: 58000 },
  { month: "Apr", rentals: 1800, revenue: 65000 },
  { month: "May", rentals: 2100, revenue: 72000 },
  { month: "Jun", rentals: 2400, revenue: 85000 },
];

// ApexCharts Configuration for Rental Trends Bar Chart
const rentalTrendsChartOptions = computed(() => ({
  chart: {
    type: "bar",
    toolbar: { show: false }, // Hide toolbar
    zoom: { enabled: false },
  },
  plotOptions: {
    bar: {
      horizontal: false,
      columnWidth: "55%", // Adjust bar width
      endingShape: "rounded", // Rounded bar tops
    },
  },
  dataLabels: {
    enabled: false, // No data labels on top of bars
  },
  stroke: {
    show: true,
    width: 2,
    colors: ["transparent"], // No border around bars
  },
  xaxis: {
    categories: rentalData.map((d) => d.month), // Use months as categories
    labels: {
      style: {
        colors: "#6B7280", // text-gray-500 equivalent for axis labels
      },
    },
    axisBorder: { show: false }, // Hide x-axis line
    axisTicks: { show: false }, // Hide x-axis ticks
  },
  yaxis: {
    labels: {
      style: {
        colors: "#6B7280", // text-gray-500 equivalent for axis labels
      },
    },
    min: 0,
    max: 2400, // Based on max rental value in data and image scale
    tickAmount: 4, // To get 0, 600, 1200, 1800, 2400
  },
  fill: {
    opacity: 1,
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
      formatter: (val) => val, // Default formatter for month name (e.g., "Jan")
    },
    y: {
      formatter: function (val: number, opts: any) {
        const seriesName = opts.w.config.series[opts.seriesIndex].name; // Get "Rentals"
        const seriesColor = opts.w.config.colors[opts.seriesIndex]; // Get the bar color (purple)
        // Format as "Rentals: 1,200" with color
        return `<span style="color: ${seriesColor};">${seriesName}: ${val.toLocaleString()}</span>`;
      },
      title: {
        formatter: (seriesName) => "", // Hide the series name title as it's included in y formatter
      },
    },
    marker: {
      show: false, // <-- IMPORTANT: Remove the colored dot/marker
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
  legend: {
    show: false, // Hide legend
  },
  colors: ["#8B5CF6"], // Main bar color (purple from image)
}));

// Series data for the Rental Trends Bar Chart
const rentalTrendsSeries = computed(() => [
  {
    name: "Rentals", // Name of the series
    data: rentalData.map((d) => d.rentals),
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
