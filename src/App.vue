<script>
import Banner from "./components/Banner.vue";
import Discover from "./components/Discover.vue";
import Footer from "./components/Footer.vue";
import TrendingEvents from "./components/TrendingEvents.vue";
// import TrendingEvents from "./components/TrendingEvents.vue";
export default {
  name: "MyComponent",

  components: {
    Banner,
    TrendingEvents,
    Discover,
    Footer,
  },
  data() {
    return {
      selectedEvent: null,
    };
  },
};
</script>

<template>
  <div>
    <Banner />
    <div class="p-10 font-semibold text-lg">
      Selected Event:
      {{ selectedEvent ? selectedEvent.title : "No event selected" }}
    </div>
    <TrendingEvents @event-selected="selectedEvent = $event" />
    <Discover />
    <Footer />
  </div>
</template>
