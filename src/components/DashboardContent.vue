<script setup lang="ts">
import { computed, defineAsyncComponent } from "vue";

// Import all section components.
import OverviewSection from "./sections/OverviewSection.vue";
import UsersSection from "./sections/UsersSection.vue";
import PropertiesSection from "./sections/PropertiesSection.vue";
import RentalsSection from "./sections/RentalsSection.vue";
import SalesSection from "./sections/SalesSection.vue";
import ContentSection from "./sections/ContentSection.vue";
import TrafficSection from "./sections/TrafficSection.vue";
import ModerationSection from "./sections/ModerationSection.vue";
import SettingsSection from "./sections/SettingsSection.vue";

interface DashboardContentProps {
  activeSection: string;
}

// Define props for the component
const props = defineProps<DashboardContentProps>();

// Use a computed property to determine which component to render
const currentSectionComponent = computed(() => {
  switch (props.activeSection) {
    case "overview":
      return OverviewSection;
    case "users":
      return UsersSection;
    case "properties":
      return PropertiesSection;
    case "rentals":
      return RentalsSection;
    case "sales":
      return SalesSection;
    case "content":
      return ContentSection;
    case "traffic":
      return TrafficSection;
    case "moderation":
      return ModerationSection;
    case "settings":
      return SettingsSection;
    default:
      return OverviewSection; // Default to OverviewSection if activeSection is not matched
  }
});
</script>

<template>
  <!-- IMPORTANT CHANGES HERE: h-screen, overflow-y-auto, no ml-65 as that should be on parent -->
  <!-- Assuming a parent component like App.vue or Layout.vue handles the sidebar and main content arrangement. -->
  <!-- If not, you might need to adjust based on your actual root layout. -->
  <div class="flex-grow p-6 bg-gray-50 overflow-y-auto ml-60">
    <!-- The ml-65 (margin-left for sidebar) should ideally be handled by the parent layout,
         e.g., if DashboardContent is a sibling to the sidebar.
         If DashboardContent itself includes the sidebar, that's a different layout.
         For now, removed it from here to manage flow better. -->
    <component :is="currentSectionComponent" />
  </div>
</template>

<style scoped>
/* No specific styles here, as Tailwind classes are applied directly */
/* The background-color is now on the div in the template */
</style>
