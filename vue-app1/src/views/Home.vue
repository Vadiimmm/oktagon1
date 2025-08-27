<template>
  <v-container>
    <v-row>
      <v-col
        v-for="movie in movies"
        :key="movie.id"
        cols="12"
        sm="6"
        md="4"
      >
        <MovieCard :movie="movie" @viewDetails="goToDetails" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
import MovieCard from '../components/MovieCard.vue'

export default {
  components: { MovieCard },
  data() {
    return {
      movies: [
        {
          id: 1,
          title: 'Интерстеллар',
          year: 2014,
          poster: 'https://image.tmdb.org/t/p/w500/nBNZadXqJSdt05SHLqgT0HuC5Gm.jpg',
          description: 'Эпическое космическое путешествие.',
        },
        {
          id: 2,
          title: 'Начало',
          year: 2010,
          poster: 'https://image.tmdb.org/t/p/w500/9gk7adHYeDvHkCSEqAvQNLV5Uge.jpg',
          description: 'Погружение в мир снов.',
        },
      ],
    }
  },
  methods: {
    goToDetails(id) {
      this.$router.push({ name: 'MovieDetails', params: { id } })
    },
  },
}
</script>
