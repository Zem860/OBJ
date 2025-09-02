<template>
  <div class="bg-white h-100 d-flex">
    <div class="left-section">
      <div>
        <div class="d-flex justify-content-between" >
            <div>
                <h3>Interview</h3>
                <p>Lorem, ipsum.</p>
            </div>
          
          <button class=" rounded-circle border border-1">
            <i class="fa-solid fa-arrow-right p-3"></i>
          </button>
        </div>
      </div>
      <div v-for="(card, i) in cards">
        <Card
          :key="i"
          :title="card.title"
          :line1="card.line1"
          :line2="card.line2"
          :img="card.img"
        />
      </div>
    </div>
    <div class="right-section">
      <p class="text-white" style="font-size: 5rem">5G///////</p>
      <p class="mb-4" style="font-size: 3rem">
        1998年、板橋のボロアパートにて誕生したD-POPSは、疾風の如く変化を続ける通信業界と共に何度も進化を遂げてきた。会社がひとりでに進化したのではない。メンバー一人ひとりの飛躍的な成長が、D-POPSを進化させてきたのだ。メンバーが成長するから会社が成長する。会社が成長するからメンバーがさらに成長する。この好循環を加速させ、日本トップクラスの成長ステージを共に創り出そう。
      </p>
      <div class="position-relative">
        <div class="content-img-card ">
           <div class="text-overlay" >我是無限的黑冠麻鷺</div>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
import Card from "./Card.vue";
const cards = [
  {
    img: "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcRx2W7SqKCHasCOnOhkTF4jZvCYYV7QR7MvCS_eHcXBOxSlq_d5ovLZcFkmRqiSnuy-SqmN4tyKQlzX5MY6b_9XzgvpYFeqa3SuNZ5GCQ",
    title: "白頭翁",
    line1: "前端工程師",
    line2: "抹茶麻糬",
  },
  {
    img: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQEm9rZGIEySQTTkUrveZTmLzobl-yhd1mZvGRGZtv7KLOPMMD_TUS_u1Fwm9p4N5gXYuzAxXLjXAgZNiQa4mu976ee6xw7IE-5E49KpQ",
    title: "夜鷺",
    line1: "後端工程師",
    line2: "南崁企鵝",
  },
  {
    img: "https://www.takao599museum.jp/treasures/wp-content/uploads/sites/2/2015/01/bird_45_detail.jpg",
    title: "綠繡眼",
    line1: "DevOps",
    line2: "島吉",
  },
];
</script>
