<template>
  <section class="pl-8 pt-16">
    <div class="max-w-sm bg-white rounded-xl shadow-md overflow-hidden">
      <!-- Image Section -->
      <div class="relative bg-orange-500 h-48 flex items-center justify-center">
        <img :src="image" :alt="title" class="object-cover h-full w-full" />
      </div>
      <!-- <div>{{ image }}</div> -->

      <!-- Card Content -->
      <div class="p-5">
        <h2 class="text-lg font-semibold">{{ title }}</h2>
        <p class="text-sm text-gray-600">{{ date }}</p>
        <p class="mt-2 text-sm text-gray-700">{{ description }}</p>

        <div class="flex items-center gap-2 mt-3 cursor-pointer">
          <a
            :href="link"
            class="inline-block text-sm font-medium text-indigo-600 hover:underline"
          >
            View details
          </a>
          <img
            src="../assets/images/Arrow--up-right.png"
            alt="arrow icon"
            class="w-4 h-4"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "EventCard",
  props: {
    title: String,
    date: String,
    description: String,
    image: String,
    link: String,
  },
  data() {
    return {};
  },
};
</script>
