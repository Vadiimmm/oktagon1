<template>
  <v-row>
    <v-col
      v-for="movie in movies"
      :key="movie.title"
      cols="12"
      md="6"
    >
      <v-card>
        <v-card-title>{{ movie.title }} ({{ movie.year }})</v-card-title>
        <v-card-text>{{ movie.description }}</v-card-text>
        <v-card-actions>
          <v-btn color="primary" text>Подробнее</v-btn>
        </v-card-actions>
      </v-card>
    </v-col>
  </v-row>
</template>

<script setup>
const movies = [
  {
    title: 'Интерстеллар',
    year: 2014,
    description: 'Эпическое космическое путешествие.',
  },
  {
    title: 'Начало',
    year: 2010,
    description: 'Погружение в мир снов.',
  },
]
</script>
