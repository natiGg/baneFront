<template>
  <v-container class="pa-6">

    <h2>Legacy Clients</h2>
    <v-data-table :items="legacy" :headers="headers">
      <template #item.actions="{ item }">
        <v-btn @click="migrate(item.id)" color="primary" >
          Migrate
        </v-btn>
      </template>
    </v-data-table>

    <h2 class="mt-8">Migrated Clients</h2>
    <v-data-table :items="migrated" :headers="headers"></v-data-table>

    <v-snackbar v-model="snackbar" timeout="2000">
      {{ message }}
    </v-snackbar>
  </v-container>
</template>

<script>
export default {
  data() {
    return {
      legacy: [],
      migrated: [],
      snackbar: false,
      message: "",
      headers: [
        { title: "ID", key: "id" },
        { title: "Name", key: "name" },
        { title: "Migrated", key: "migrated" },
        { title: "Actions", key: "actions", sortable: false }
      ]
    };
  },
  methods: {
    async loadData() {
      this.legacy = await fetch("http://localhost:8080/api/legacy/clients").then(r => r.json());
      this.migrated = await fetch("http://localhost:8080/api/new/clients").then(r => r.json());
    },
async migrate(id) {
  try {
    const res = await fetch(`http://localhost:8080/api/migrate/${id}`, {
      method: "POST"
    });

    // Read backend message (text or JSON)
    const message = await res.text();  

    // Show it in snackbar
    this.message = message;
    this.snackbar = true;

    // Reload data only if successful (optional)
    if (res.ok) {
      this.loadData();
    }

  } catch (error) {
    this.message = "Something went wrong";
    this.snackbar = true;
  }
}
  },
  mounted() {
    this.loadData();
  }
}
</script>