<template>

<div class="card">

  <img :src="image" class="card-image">

  <h2>{{ title }}</h2>

  <p>{{ description }}</p>

</div>

</template>

<script setup>

defineProps({
  title: String,
  description: String,
  image: String
})

</script>

<style>

.card{
  border:1px solid #440000;
  padding:20px;
  border-radius:10px;
  width:260px;
  background:#222020;
  color:white;
  text-align:center;
}

.card-image{
  width:100%;
  height:160px;
  object-fit:cover;
  border-radius:6px;
  margin-bottom:10px;
}

.card h2{
  margin-bottom:10px;
}

</style>