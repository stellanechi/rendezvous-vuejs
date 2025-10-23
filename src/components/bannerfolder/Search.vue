<script>
export default {
  data() {
    return {};
  },
};
</script>
<template>
  <div>
    <div
      class="relative z-10 flex items-center justify-center min-h-screen px-6 pt-22"
    >
      <div class="max-w-6xl mx-auto grid lg:grid-cols-2 gap-12 items-center">
        <!-- Left Content -->
        <div class="text-white space-y-8">
          <p class="text-2xl md:text-3xl lg:text-3xl font-bold">
            Ready to Rock? Discover the
            <span>Hottest Events</span>
            Here – Your Calendar's New Best Friend!
          </p>
        </div>

        <!-- Right Content - Search Box -->
        <!-- <div class="lg:ml-auto w-full max-w-md"></div> -->
        <div class="w-full max-w-md">
          <div
            class="flex flex-row bg-white bg-opacity-95 backdrop-blur-xl rounded-2xl p-6 shadow-2xl border border-white border-opacity-40"
          >
            <!-- Search Input -->
            <div class="relative mb-4">
              <div
                class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none"
              >
                <svg
                  class="h-5 w-5 text-gray-400"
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
              <input
                type="text"
                placeholder="Search for an event"
                class="w-full pl-12 pr-4 py-3 bg-white bg-opacity-80 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent text-gray-800 placeholder-gray-500 transition-all duration-200"
              />
            </div>

            <!-- Categories Dropdown -->
            <div class="relative mb-6">
              <select
                class="w-full px-4 py-3 bg-white bg-opacity-80 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent text-gray-800 appearance-none cursor-pointer transition-all duration-200"
              >
                <option>Categories</option>
                <option>Concerts</option>
                <option>Sports</option>
                <option>Theater</option>
                <option>Comedy</option>
                <option>Festivals</option>
              </select>
              <div
                class="absolute inset-y-0 right-0 flex items-center pr-4 pointer-events-none"
              >
                <svg
                  class="h-5 w-5 text-gray-400"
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
            </div>

            <!-- Search Button -->
            <button
              class="w-full bg-purple-600 hover:bg-purple-700 text-white py-3 rounded-xl font-semibold transition-all duration-200 shadow-lg hover:shadow-xl transform hover:-translate-y-0.5"
            >
              Search
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
