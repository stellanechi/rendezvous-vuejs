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
    <div>
      Selected Evenet:
      {{ selectedEvent ? selectedEvent.title : "No event selected" }}
    </div>
    <TrendingEvents />
    <Discover />
    <Footer />
  </div>
</template>
