<script setup lang="ts">
defineProps<{
  headers: string[]
  rows: string[][]
}>()
</script>

<template>
  <div class="sg-table-container">
    <table class="sg-table">
      <thead>
        <tr>
          <th v-for="h in headers" :key="h">{{ h }}</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(row, i) in rows" :key="i">
          <td v-for="(cell, j) in row" :key="j">{{ cell }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.sg-table-container {
  margin-top: 40px;
  border-top: 1px solid var(--theme-accent);
}
.sg-table {
  width: 100%;
  border-collapse: collapse;
}
th {
  text-align: left;
  padding: 12px 16px;
  font-family: var(--theme-mono);
  font-size: 12px;
  letter-spacing: 2px;
  text-transform: uppercase;
  background: rgba(200, 168, 112, 0.1);
  border-bottom: 1px solid var(--theme-accent);
}
td {
  padding: 16px;
  border-bottom: 1px solid rgba(200, 168, 112, 0.2);
  font-size: 18px;
}
</style>
