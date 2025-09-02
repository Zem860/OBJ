<template>
  <div class="card-custom d-flex">
    <div>
    <img class="img-fluid" style="width: 200px" :src="img" alt="" />
          <p class="bg-info" style="margin-right: -20px;" >{{ quotes }}</p>

</div>
    <div class="d-flex flex-column">
      <p>{{ line1 }}</p>
      <p>{{ line2 }}</p>
      <h3>{{ title }}</h3>
      <div class="align-self-end my-auto">
        <button class="rounded-circle border border-dark border-1 p-3">
          <i class="fa-solid fa-arrow-right "></i> 
        </button>
      </div>
    </div>

  </div>
</template>
<script setup>
import { defineProps } from "vue";

const props = defineProps({
  img: { type: String, defualt: "" },
  line1: { type: String, default: "" },
  line2: { type: String, defualt: "" },
  title: { type: String, default: "白頭翁" },
  quotes: { type: String, default: "人人為我我為人人" },
});
</script>
<style></style>
