<template>
    <Swiper :modules="[Navigation, Pagination]" :slides-per-view="3"  :space-between="20" :loop="true" :breakpoints="{
        0: { slidesPerView: 1 },
        768: { slidesPerView: 2 },
        1025: { slidesPerView: 3 },

    }" navigation pagination>
        <SwiperSlide v-for="(item, i) in items" :key="i">
            <div class="card">
                <img :src="item.img" alt="">

            </div>
            <div class="card-body">
                <small>{{ item.tag }}</small>
                <h3>{{item.title  }}</h3>
            </div>
        </SwiperSlide>
    </Swiper>
</template>
<script setup>
import { Swiper, SwiperSlide } from 'swiper/vue'
import { Navigation, Pagination } from 'swiper/modules'

import 'swiper/css'
import 'swiper/css/navigation'
import 'swiper/css/pagination'
const items = [
    { tag: 'Culture03', title: '18273912329817', img: 'https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSela9exBlqjcUu41FU22aU60UFam2rZcTPvvUVtls3O2cU8YOURzkUNUeQQCDdgg34orRtuKRyDai_TzjXrDUd9w' }
]

</script>
