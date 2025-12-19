<template>
  <div class="app">
    <h1>GitHub Repositories (使用者: sindresorhus)</h1>
    <div class="app" ref="container">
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
    </div>
    <div v-if="loading" class="loading">載入中...</div>
    <div v-if="finished" class="finished">已載入全部資料</div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import axios from "axios";

const repos = ref([]);
const page = ref(1);
const perPage = 10;
const loading = ref(false);
const finished = ref(false);
const username = "sindresorhus"; // 可更改
const container = ref(null);

// 取得 repo
const fetchRepos = async () => {
  if (loading.value || finished.value) return;
  loading.value = true;
  try {
    const token = import.meta.env.VITE_GITHUB_TOKEN;
    const res = await axios.get(`https://api.github.com/users/${username}/repos`, {
      headers: { Authorization: `token ${token}` },
      params: {
        per_page: perPage,
        page: page.value,
      },
    });
    if (res.data.length === 0) {
      finished.value = true;
      console.log("已無更多資料");
    } else {
      repos.value.push(...res.data);
      page.value += 1;
    }
  } catch (error) {
    console.error(error);
    console.log("錯誤發生");
  } finally {
    loading.value = false;
    console.log("載入完成");
  }
};

let throttleTimer = null;
const handleScroll = () => {
  if (throttleTimer) return;

  const el = container.value;
  if (!el) return;

  throttleTimer = setTimeout(() => {
    const { scrollHeight, scrollTop, clientHeight } = el;
    if (scrollTop + clientHeight >= scrollHeight - 10) {
      fetchRepos();
    }
    throttleTimer = null;
  }, 500);
};

onMounted(() => {
  fetchRepos();
  window.addEventListener("scroll", handleScroll);
  if (container.value) {
    container.value.addEventListener("scroll", handleScroll);
  }
});

onUnmounted(() => {
  if (container.value) {
    container.value.removeEventListener("scroll", handleScroll);
  }
});
</script>

<style>
.app {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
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
  }

  td {
    padding: 4px;
    border: 1px solid #ccc;
    text-align: center;
  }
}
</style>
