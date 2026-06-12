<script setup>
import { computed, ref } from 'vue';
import MetricCard from './components/MetricCard.vue';
import { articles as seedArticles } from './data/articles';

const keyword = ref('');
const status = ref('All');
const articles = ref(seedArticles);

const filteredArticles = computed(() => {
  const term = keyword.value.trim().toLowerCase();

  return articles.value.filter((article) => {
    const matchesStatus = status.value === 'All' || article.status === status.value;
    const matchesKeyword =
      !term ||
      [article.title, article.category, article.summary, article.author].join(' ').toLowerCase().includes(term);

    return matchesStatus && matchesKeyword;
  });
});

const publishedCount = computed(() => articles.value.filter((article) => article.status === 'Published').length);
const draftCount = computed(() => articles.value.filter((article) => article.status === 'Draft').length);
const totalViews = computed(() => articles.value.reduce((sum, article) => sum + article.views, 0));
</script>

<template>
  <main class="app-shell">
    <aside class="sidebar">
      <div class="brand">
        <span>BA</span>
        <div>
          <strong>Blog Admin</strong>
          <small>Content CMS</small>
        </div>
      </div>
      <nav>
        <a class="active" href="#dashboard">Dashboard</a>
        <a href="#articles">Articles</a>
        <a href="#editor">Editor</a>
        <a href="#settings">Settings</a>
      </nav>
    </aside>

    <section class="workspace">
      <header class="topbar">
        <div>
          <p class="eyebrow">Personal Blog CMS</p>
          <h1>Manage articles with a focused publishing workflow.</h1>
        </div>
        <button type="button">New Article</button>
      </header>

      <section id="dashboard" class="metrics">
        <MetricCard label="Published" :value="publishedCount" hint="Live articles" />
        <MetricCard label="Drafts" :value="draftCount" hint="Waiting for review" />
        <MetricCard label="Total Views" :value="totalViews" hint="Across all articles" />
      </section>

      <section id="articles" class="panel">
        <div class="panel-header">
          <div>
            <p class="eyebrow">Articles</p>
            <h2>Content Library</h2>
          </div>
          <div class="filters">
            <input v-model="keyword" type="search" placeholder="Search articles" />
            <select v-model="status">
              <option>All</option>
              <option>Published</option>
              <option>Draft</option>
            </select>
          </div>
        </div>

        <div class="table">
          <div class="table-row table-head">
            <span>Title</span>
            <span>Category</span>
            <span>Status</span>
            <span>Views</span>
          </div>
          <article v-for="article in filteredArticles" :key="article.id" class="table-row">
            <div>
              <strong>{{ article.title }}</strong>
              <p>{{ article.summary }}</p>
            </div>
            <span>{{ article.category }}</span>
            <span class="status" :class="{ draft: article.status === 'Draft' }">{{ article.status }}</span>
            <span>{{ article.views }}</span>
          </article>
        </div>
      </section>

      <section id="editor" class="panel editor">
        <div>
          <p class="eyebrow">Editor</p>
          <h2>Article Draft</h2>
        </div>
        <form>
          <input type="text" value="Designing a Blog Reading Flow" aria-label="Article title" />
          <div class="form-grid">
            <input type="text" value="Frontend" aria-label="Category" />
            <input type="text" value="https://images.unsplash.com/photo-1499750310107-5fef28a66643" aria-label="Cover URL" />
          </div>
          <textarea aria-label="Article content">## Reading flow

A complete blog experience needs a list page, filters, article details, and clear navigation back to the archive.</textarea>
          <button type="button">Save Draft</button>
        </form>
      </section>
    </section>
  </main>
</template>
