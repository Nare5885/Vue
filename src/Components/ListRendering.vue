<script setup>
import { ref } from 'vue';

const names = ["Ana", "Nare", "David", "Pablo"];
</script>

<template>
    <ul>
<li v-for="(name, index) in names" :key="name">{{ name }}</li>

    </ul>
</template>


<style></style>


