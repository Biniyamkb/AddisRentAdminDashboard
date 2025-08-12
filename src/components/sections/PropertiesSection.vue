<template>
  <div class="space-y-6">
    <!-- Section Header and Add Property Button -->
    <div class="flex justify-between items-center">
      <div>
        <h1 class="text-3xl font-bold text-gray-900">Property Management</h1>
        <p class="text-gray-500 text-lg">Review and manage property listings</p>
      </div>
      <!-- Changed button background to black and hover to gray-800 -->
      <button
        class="bg-black hover:bg-gray-800 text-white font-semibold py-2 px-4 rounded-md inline-flex items-center transition-colors duration-200"
      >
        <Building class="w-4 h-4 mr-2" />
        Add Property
      </button>
    </div>

    <!-- Property Statistics Cards -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
      <div
        v-for="stat in propertyStats"
        :key="stat.label"
        class="bg-white p-6 rounded-lg shadow-md"
      >
        <div class="pb-2">
          <h3 class="text-sm font-medium text-gray-500">{{ stat.label }}</h3>
        </div>
        <div class="text-3xl font-bold text-gray-900">
          {{ stat.value.toLocaleString() }}
        </div>
        <p
          :class="`text-xs ${
            stat.change.startsWith('+') ? 'text-green-600' : 'text-red-600'
          }`"
        >
          {{ stat.change }}
        </p>
      </div>
    </div>

    <!-- Properties Table Card -->
    <!-- Added 'relative' for sticky table header positioning -->
    <div class="bg-white p-6 rounded-lg shadow-md relative">
      <div
        class="flex flex-col sm:flex-row gap-4 items-start sm:items-center justify-between mb-4"
      >
        <h3 class="text-xl font-semibold text-gray-900">Property Listings</h3>
        <div class="flex flex-col sm:flex-row gap-2 w-full sm:w-auto">
          <!-- Search Input -->
          <div class="relative">
            <Search
              class="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400 w-4 h-4"
            />
            <!-- Equivalent to <Input> with value and onChange -->
            <input
              type="text"
              placeholder="Search properties..."
              v-model="searchTerm"
              class="border border-gray-300 rounded-md px-4 py-2 pl-10 w-full sm:w-64 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
            />
          </div>

          <!-- Property Type Select -->
          <select
            v-model="filterType"
            class="border border-gray-300 rounded-md px-4 py-2 w-full sm:w-40 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
          >
            <option value="all">All Types</option>
            <option value="apartment">Apartment</option>
            <option value="house">House</option>
            <option value="commercial">Commercial</option>
            <option value="land">Land</option>
          </select>

          <!-- Status Select -->
          <select
            v-model="filterStatus"
            class="border border-gray-300 rounded-md px-4 py-2 w-full sm:w-40 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
          >
            <option value="all">All Status</option>
            <option value="approved">Approved</option>
            <option value="pending">Pending</option>
            <option value="rejected">Rejected</option>
          </select>
        </div>
      </div>

      <!-- Property Listings Table -->
      <!-- Removed overflow-x-auto, changed max-height calc, added rounded-b-lg -->
      <div class="overflow-y-auto max-h-[calc(100vh-350px)] rounded-b-lg">
        <table class="min-w-full divide-y divide-gray-200">
          <!-- Added sticky top-0 to keep the table header visible on scroll -->
          <thead class="bg-gray-50 sticky top-0 z-10">
            <tr>
              <th
                scope="col"
                class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider"
              >
                Title
              </th>
              <th
                scope="col"
                class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider"
              >
                Owner
              </th>
              <th
                scope="col"
                class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider"
              >
                Type
              </th>
              <th
                scope="col"
                class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider"
              >
                Location
              </th>
              <th
                scope="col"
                class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider"
              >
                Price
              </th>
              <th
                scope="col"
                class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider"
              >
                Status
              </th>
              <th
                scope="col"
                class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider"
              >
                Views
              </th>
              <th
                scope="col"
                class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider"
              >
                Actions
              </th>
            </tr>
          </thead>
          <tbody class="bg-white divide-y divide-gray-200">
            <tr v-for="property in filteredProperties" :key="property.id">
              <!-- Changed whitespace-nowrap/truncate to whitespace-normal/break-words to allow wrapping and remove horizontal scroll -->
              <td
                class="px-6 py-4 text-sm font-medium text-gray-900 break-words"
              >
                {{ property.title }}
              </td>
              <td class="px-6 py-4 whitespace-normal text-sm text-gray-500">
                {{ property.owner }}
              </td>
              <td class="px-6 py-4 whitespace-normal text-sm text-gray-500">
                <span
                  class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-gray-100 text-gray-800"
                >
                  {{ property.type }}
                </span>
              </td>
              <td class="px-6 py-4 whitespace-normal text-sm text-gray-500">
                {{ property.location }}
              </td>
              <td class="px-6 py-4 whitespace-normal text-sm text-gray-500">
                {{ property.price }}
              </td>
              <td class="px-6 py-4 whitespace-normal text-sm text-gray-500">
                <span
                  :class="getStatusColor(property.status)"
                  class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium"
                >
                  {{ property.status }}
                </span>
              </td>
              <td class="px-6 py-4 whitespace-normal text-sm text-gray-500">
                {{ property.views }}
              </td>
              <td
                class="px-6 py-4 text-right text-sm font-medium whitespace-normal"
              >
                <div class="flex items-center justify-end gap-2">
                  <template v-if="property.status === 'Pending'">
                    <button
                      class="text-green-600 hover:text-green-800 p-2 rounded-md transition-colors duration-200"
                      aria-label="Approve property"
                      @click="approveProperty(property.id)"
                    >
                      <CheckCircle class="h-4 w-4" />
                    </button>
                    <button
                      class="text-red-600 hover:text-red-800 p-2 rounded-md transition-colors duration-200"
                      aria-label="Reject property"
                      @click="rejectProperty(property.id)"
                    >
                      <XCircle class="h-4 w-4" />
                    </button>
                  </template>

                  <!-- Basic Dropdown Menu (functional, but not fully styled/accessible as a custom component) -->
                  <div class="relative inline-block text-left">
                    <button
                      class="h-8 w-8 p-0 inline-flex items-center justify-center text-gray-500 hover:bg-gray-100 rounded-md transition-colors duration-200"
                      aria-label="Open menu"
                      @click="toggleDropdown(property.id)"
                    >
                      <span class="sr-only">Open menu</span>
                      <MoreHorizontal class="h-4 w-4" />
                    </button>

                    <div
                      v-if="openDropdownId === property.id"
                      class="origin-top-right absolute right-0 mt-2 w-48 rounded-md shadow-lg bg-white ring-1 ring-black ring-opacity-5 focus:outline-none z-10"
                      role="menu"
                      aria-orientation="vertical"
                      aria-labelledby="menu-button"
                    >
                      <div class="py-1" role="none">
                        <button
                          class="flex items-center w-full px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
                          role="menuitem"
                          @click="viewDetails(property)"
                        >
                          <Eye class="w-4 h-4 mr-2" />
                          View Details
                        </button>
                        <button
                          class="w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
                          role="menuitem"
                          @click="editProperty(property)"
                        >
                          <span class="mr-2">✏️</span> Edit Property
                        </button>
                        <button
                          class="w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
                          role="menuitem"
                          @click="contactOwner(property.owner, property.id)"
                        >
                          <span class="mr-2">📧</span> Contact Owner
                        </button>
                        <button
                          class="w-full text-left px-4 py-2 text-sm text-red-600 hover:bg-red-50 hover:text-red-700"
                          role="menuitem"
                          @click="removeListing(property.id)"
                        >
                          <span class="mr-2">🗑️</span> Remove Listing
                        </button>
                      </div>
                    </div>
                  </div>
                </div>
              </td>
            </tr>
            <tr v-if="filteredProperties.length === 0">
              <td colspan="8" class="text-center py-8 text-gray-500">
                No properties found matching your criteria.
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from "vue";
import { onMounted, onUnmounted } from "vue"; // Import for lifecycle hooks

// --- Icon Imports for Vue ---
import {
  MoreHorizontal,
  Search,
  Building,
  CheckCircle,
  XCircle,
  Eye,
} from "lucide-vue-next";

// Define a type for property data for better type checking
interface Property {
  id: number;
  title: string;
  owner: string;
  type: string;
  location: string;
  price: string;
  status: string;
  dateSubmitted: string;
  views: number;
}

// Reactive state variables
const searchTerm = ref("");
const filterType = ref("all");
const filterStatus = ref("all");
const openDropdownId = ref<number | null>(null);

// Data for properties table (added more data for scroll testing)
const propertyData = ref<Property[]>([
  {
    id: 1,
    title: "Modern 2BR Apartment in Bole",
    owner: "Meron Tadesse",
    type: "Apartment",
    location: "Bole",
    price: "$1,200/month",
    status: "Approved",
    dateSubmitted: "2024-02-20",
    views: 234,
  },
  {
    id: 2,
    title: "Luxury Villa in Kazanchis",
    owner: "Abebe Kebede",
    type: "House",
    location: "Kazanchis",
    price: "$2,500/month",
    status: "Pending",
    dateSubmitted: "2024-02-22",
    views: 67,
  },
  {
    id: 3,
    title: "Commercial Space in CMC",
    owner: "Sara Mohammed",
    type: "Commercial",
    location: "CMC",
    price: "$3,000/month",
    status: "Rejected",
    dateSubmitted: "2024-02-18",
    views: 45,
  },
  {
    id: 4,
    title: "Studio Apartment in Piassa",
    owner: "Daniel Haile",
    type: "Apartment",
    location: "Piassa",
    price: "$800/month",
    status: "Approved",
    dateSubmitted: "2024-02-21",
    views: 156,
  },
  {
    id: 5,
    title: "Land Plot in Gerji",
    owner: "Yonas Bekele",
    type: "Land",
    location: "Gerji",
    price: "$150,000",
    status: "Pending",
    dateSubmitted: "2024-02-23",
    views: 89,
  },
  // Added more properties to test scrolling if needed
  {
    id: 6,
    title: "Modern 3BR House",
    owner: "John Doe",
    type: "House",
    location: "Bole",
    price: "$1,800/month",
    status: "Approved",
    dateSubmitted: "2024-03-01",
    views: 300,
  },
  {
    id: 7,
    title: "Retail Store",
    owner: "Jane Smith",
    type: "Commercial",
    location: "Piassa",
    price: "$1,500/month",
    status: "Approved",
    dateSubmitted: "2024-03-05",
    views: 120,
  },
  {
    id: 8,
    title: "Large Land Parcel",
    owner: "Bob Johnson",
    type: "Land",
    location: "Gerji",
    price: "$250,000",
    status: "Pending",
    dateSubmitted: "2024-03-10",
    views: 70,
  },
  {
    id: 9,
    title: "Cozy Studio",
    owner: "Alice Brown",
    type: "Apartment",
    location: "CMC",
    price: "$700/month",
    status: "Rejected",
    dateSubmitted: "2024-03-12",
    views: 30,
  },
  {
    id: 10,
    title: "Family Home",
    owner: "Charlie Green",
    type: "House",
    location: "Kazanchis",
    price: "$2,200/month",
    status: "Approved",
    dateSubmitted: "2024-03-15",
    views: 250,
  },
  {
    id: 11,
    title: "Office Space",
    owner: "Diana White",
    type: "Commercial",
    location: "Bole",
    price: "$4,000/month",
    status: "Pending",
    dateSubmitted: "2024-03-18",
    views: 90,
  },
  {
    id: 12,
    title: "Urban Plot",
    owner: "Eve Black",
    type: "Land",
    location: "Piassa",
    price: "$100,000",
    status: "Approved",
    dateSubmitted: "2024-03-20",
    views: 50,
  },
  {
    id: 13,
    title: "Luxury Apartment",
    owner: "Frank Blue",
    type: "Apartment",
    location: "Gerji",
    price: "$2,000/month",
    status: "Approved",
    dateSubmitted: "2024-03-22",
    views: 180,
  },
  {
    id: 14,
    title: "Duplex House",
    owner: "Grace Red",
    type: "House",
    location: "CMC",
    price: "$3,000/month",
    status: "Pending",
    dateSubmitted: "2024-03-25",
    views: 110,
  },
  {
    id: 15,
    title: "Shop Front",
    owner: "Harry Yellow",
    type: "Commercial",
    location: "Kazanchis",
    price: "$1,800/month",
    status: "Rejected",
    dateSubmitted: "2024-03-28",
    views: 25,
  },
]);

// Data for property statistics cards
const propertyStats = [
  { label: "Total Listings", value: 8432, change: "+8.2%" },
  { label: "Pending Approval", value: 124, change: "+15%" },
  { label: "Approved Today", value: 45, change: "+12%" },
  { label: "Rejected", value: 23, change: "-5%" },
];

// Computed property for filtered properties
const filteredProperties = computed(() => {
  return propertyData.value.filter((property) => {
    const matchesSearch =
      property.title.toLowerCase().includes(searchTerm.value.toLowerCase()) ||
      property.owner.toLowerCase().includes(searchTerm.value.toLowerCase()) ||
      property.location.toLowerCase().includes(searchTerm.value.toLowerCase());
    const matchesType =
      filterType.value === "all" ||
      property.type.toLowerCase() === filterType.value;
    const matchesStatus =
      filterStatus.value === "all" ||
      property.status.toLowerCase() === filterStatus.value;

    return matchesSearch && matchesType && matchesStatus;
  });
});

// Function to get status-specific Tailwind classes
const getStatusColor = (status: string) => {
  switch (status.toLowerCase()) {
    case "approved":
      return "bg-green-100 text-green-800";
    case "pending":
      return "bg-yellow-100 text-yellow-800";
    case "rejected":
      return "bg-red-100 text-red-800";
    default:
      return "bg-gray-100 text-gray-800";
  }
};

// Function to toggle the dropdown for a specific property
const toggleDropdown = (id: number) => {
  openDropdownId.value = openDropdownId.value === id ? null : id;
};

// --- New Functions for Dropdown Actions ---

const viewDetails = (property: Property) => {
  console.log(
    "Viewing details for property:",
    property.title,
    "(ID:",
    property.id,
    ")"
  );
  openDropdownId.value = null; // Close dropdown after action
  // In a real application, you would navigate to a detailed view:
  // router.push({ name: 'PropertyDetails', params: { id: property.id } });
};

const editProperty = (property: Property) => {
  console.log("Editing property:", property.title, "(ID:", property.id, ")");
  openDropdownId.value = null; // Close dropdown after action
  // In a real application, you would navigate to an edit form:
  // router.push({ name: 'EditProperty', params: { id: property.id } });
};

const contactOwner = (ownerName: string, propertyId: number) => {
  console.log("Contacting owner:", ownerName, "for property ID:", propertyId);
  openDropdownId.value = null; // Close dropdown after action
  // In a real application, you might:
  // - Open a modal with a contact form.
  // - Redirect to a "contact us" page with pre-filled info.
  // - Send an email directly (though client-side email sending is not ideal for backend logic).
  alert(`Initiating contact with ${ownerName} for property ID: ${propertyId}`);
};

const removeListing = (id: number) => {
  if (confirm("Are you sure you want to remove this listing?")) {
    console.log("Removing listing with ID:", id);
    // In a real application, you would make an API call to delete the property:
    // try {
    //   await deletePropertyApi(id);
    //   propertyData.value = propertyData.value.filter(p => p.id !== id);
    //   alert("Property removed successfully!");
    // } catch (error) {
    //   console.error("Error removing property:", error);
    //   alert("Failed to remove property.");
    // }

    // For demonstration, filter it out immediately from the local data
    propertyData.value = propertyData.value.filter((p) => p.id !== id);
    alert("Property removed successfully (simulated)! Check console.");
  }
  openDropdownId.value = null; // Close dropdown after action
};

// --- New Functions for Approve/Reject (for pending status) ---
const approveProperty = (id: number) => {
  const propertyIndex = propertyData.value.findIndex((p) => p.id === id);
  if (propertyIndex !== -1) {
    propertyData.value[propertyIndex].status = "Approved";
    console.log(`Property ID ${id} approved!`);
    // Here you would typically make an API call to update the status on the backend
  }
};

const rejectProperty = (id: number) => {
  const propertyIndex = propertyData.value.findIndex((p) => p.id === id);
  if (propertyIndex !== -1) {
    propertyData.value[propertyIndex].status = "Rejected";
    console.log(`Property ID ${id} rejected!`);
    // Here you would typically make an API call to update the status on the backend
  }
};

// Handle clicks outside the dropdown to close it
const handleClickOutside = (event: MouseEvent) => {
  if (openDropdownId.value !== null) {
    const dropdownContainer = document.querySelector(
      `.relative .inline-block.text-left:has(button[aria-label="Open menu"])`
    );

    // Check if the clicked element is outside the dropdown container
    // and if the dropdown is currently open.
    if (
      dropdownContainer &&
      !dropdownContainer.contains(event.target as Node)
    ) {
      openDropdownId.value = null;
    }
  }
};

onMounted(() => {
  document.addEventListener("click", handleClickOutside);
});

onUnmounted(() => {
  document.removeEventListener("click", handleClickOutside);
});
</script>

<style scoped>
/*
  With Tailwind CSS, this <style> block will likely remain empty
  or contain minimal custom CSS if Tailwind utilities don't cover a
  very specific design detail. The 'scoped' attribute keeps styles local.
*/
</style>
