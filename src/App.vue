<template>
  <div class="app">
    <h1>GitHub Repositories (使用者: sindresorhus)</h1>
    <table>
      <thead>
        <tr>
          <th>名稱</th>
          <th>描述</th>
          <th>連結</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="repo in repos" :key="repo.id">
          <td>{{ repo.name }}</td>
          <td>{{ repo.description }}</td>
          <td><a :href="repo.html_url" target="_blank">Repository Link</a></td>
        </tr>
      </tbody>
    </table>
    <div v-if="loading" class="loading">載入中...</div>
    <div v-if="finished" class="finished">已載入全部資料</div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const repos = ref([]);
const loading = ref(false);
const finished = ref(false);
const username = "sindresorhus"; // 可更改

// 取得 repo
const fetchRepos = async () => {
  if (loading.value || finished.value) return;
  loading.value = true;
  try {
    const res = await axios.get(`https://api.github.com/users/${username}/repos`);
    if (res.data.length === 0) {
      finished.value = true;
      console.log("已無更多資料");
    } else {
      repos.value.push(...res.data);
    }
  } catch (error) {
    console.error(error);
    console.log("錯誤發生");
  } finally {
    loading.value = false;
    console.log("載入完成");
  }
};

onMounted(() => {
  fetchRepos();
});
</script>

<style>
.app {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
}
.repo {
  border-bottom: 1px solid #ccc;
  padding: 10px 0;
}
.loading,
.finished {
  text-align: center;
  margin: 20px 0;
  font-weight: bold;
}
table {
  margin: 6px;
  border-collapse: collapse;
  font-size: 16px;

  thead {
    background-color: #ddd;
    position: sticky;
    top: 0;
    z-index: 2;

    button {
      border: none;
      background-color: transparent;
      padding: 0 4px;
      cursor: pointer;

      &.active {
        color: red;
      }
    }
  }

  td {
    padding: 4px;
    border: 1px solid #ccc;
    text-align: center;
  }

  .num {
    text-align: right;
    padding-right: 8px;
  }

  .table-body-container {
    position: relative;
    overflow: hidden;
  }

  .table-body-spacer {
    width: 1px;
    visibility: hidden;
  }
}
</style>
