<template>
  <v-container>
    <v-card>
      <v-card-title>Информация о фильме #{{ movieId }}</v-card-title>
      <v-card-text>
        Здесь могла бы быть подробная информация о фильме (например, через API).
      </v-card-text>
      <v-card-actions>
        <v-btn color="primary" @click="$router.back()">Назад</v-btn>
      </v-card-actions>
    </v-card>
  </v-container>
</template>

<script>
export default {
  computed: {
    movieId() {
      return this.$route.params.id
    },
  },
}
</script>
