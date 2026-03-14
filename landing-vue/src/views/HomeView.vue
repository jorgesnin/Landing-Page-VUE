<template>

<Navbar />

<section class="hero">

  <h2>Conoce los diferentes tipos de vampiros</h2>

</section>

<div class="container">

  <Card
    v-for="card in cards"
    :key="card.id"
    :title="card.title"
    :description="card.description"
    :image="card.image"
  />

</div>

</template>

<script setup>

import { ref, onMounted } from "vue"

import Navbar from "../components/Navbar.vue"
import Card from "../components/Card.vue"

import data from "../data/cards.json"

const cards = ref([])

onMounted(()=>{

  cards.value = data

})

</script>

<style>

.hero{
  text-align:center;
  margin-top:40px;
}

.container{
  display:flex;
  justify-content:center;
  gap:20px;
  margin-top:30px;
  flex-wrap:wrap;
}

</style>