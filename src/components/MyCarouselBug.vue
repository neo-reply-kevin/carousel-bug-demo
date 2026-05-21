<script setup lang="ts">
import { computed, ref } from "vue";
import { Carousel, Slide, Navigation, Pagination } from "vue3-carousel";
import "vue3-carousel/dist/carousel.css";

const slides = ["Slide 1", "Slide 2", "Slide 3", "Slide 4", "Slide 5"];

const breakpointSm = { width: 576, name: "sm" } as const;
const breakpointLg = { width: 1024, name: "lg" } as const;
const breakpoint3xl = { width: 1668, name: "3xl" } as const;
const breakpoint4xl = { width: 1800, name: "4xl" } as const;

const responsiveBreakpoints = computed(() => {
  return {
    [breakpointSm.width]: {
      itemsToShow: 3,
    },
    [breakpointLg.width]: {
      itemsToShow: 4,
    },
    [breakpoint3xl.width]: {
      itemsToShow: 5,
    },
    [breakpoint4xl.width]: {
      itemsToShow: 6,
    },
  };
});

const items = ref<number>(3);

const visibleElementsCount = computed(() => {
  return items.value;
});
</script>

<template>
  <Carousel
    :items-to-show="visibleElementsCount"
    :wrap-around="true"
    snap-align="start"
  >
    <Slide v-for="(slide, i) in slides" :key="i">
      <div class="slide-wrapper">
        <div class="slide-content">{{ slide }}</div>
      </div>
    </Slide>

    <template #addons>
      <Navigation />
      <Pagination />
    </template>
  </Carousel>
  <div>
    <button type="button" @click="items--" class="btn">-</button>
    <button type="button" @click="items++" class="btn">+</button>
  </div>
</template>

<style scoped>
.slide-wrapper {
  padding: 0 8px;
  width: 100%;
}

.slide-content {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 200px;
  width: 100%;
  font-size: 1.5rem;
  background: #f0f0f0;
  border-radius: 8px;
}

button.btn {
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
  border: 1px solid #e0e0e0;
  background-color: #f0f0f0;
  cursor: pointer;
}
</style>
