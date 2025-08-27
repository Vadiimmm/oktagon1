<template>
  <v-card class="ma-4" max-width="300">
    <v-img :src="movie.poster" height="400px" />
    <v-card-title>{{ movie.title }}</v-card-title>
    <v-card-subtitle>{{ movie.year }}</v-card-subtitle>
    <v-card-text>{{ movie.description }}</v-card-text>
    <v-card-actions>
      <v-btn color="primary" @click="$emit('viewDetails', movie.id)">
        Подробнее
      </v-btn>
    </v-card-actions>
  </v-card>
</template>

<script>
export default {
  props: {
    movie: Object,
  },
}
</script>
