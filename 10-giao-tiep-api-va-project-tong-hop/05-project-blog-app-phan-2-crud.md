# Giai đoạn 10 - Bài 5: Blog App — Phần 2: CRUD, đăng nhập, comment

## Mục tiêu

Phần 2 của project Blog App. Implement đầy đủ chức năng business.

Sau bài này bạn sẽ:

- Build **PostListView** với pagination + search + filter.
- Build **PostDetailView** với content + like + comments.
- Build **CommentForm** + **CommentList**.
- Build **AdminPosts** với CRUD (create / edit / delete).
- Build **PostEditor** (markdown hoặc rich text basic).
- Optimistic update cho like.
- Pagination & infinite scroll patterns.
- Hoàn thiện app sẵn sàng deploy.

## Lý thuyết

### 1. Posts store

`src/stores/posts.js`:

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { postsApi } from '@/api/posts';

export const usePostsStore = defineStore('posts', () => {
  const list = ref([]);
  const detailCache = ref({});
  const currentPage = ref(1);
  const pageSize = ref(10);
  const totalPosts = ref(0);
  const searchQuery = ref('');
  const tag = ref('');
  const loading = ref(false);
  const error = ref(null);

  const totalPages = computed(() =>
    Math.ceil(totalPosts.value / pageSize.value)
  );

  async function fetchList() {
    loading.value = true;
    error.value = null;
    try {
      const result = await postsApi.list({
        page: currentPage.value,
        pageSize: pageSize.value,
        q: searchQuery.value || undefined,
        tag: tag.value || undefined,
      });
      list.value = result.items;
      totalPosts.value = result.total;
    } catch (e) {
      error.value = e.response?.data?.message || e.message;
    } finally {
      loading.value = false;
    }
  }

  async function fetchDetail(slugOrId) {
    if (detailCache.value[slugOrId]) {
      return detailCache.value[slugOrId];
    }
    loading.value = true;
    try {
      const post = await postsApi.get(slugOrId);
      detailCache.value[slugOrId] = post;
      return post;
    } finally {
      loading.value = false;
    }
  }

  async function createPost(data) {
    const post = await postsApi.create(data);
    list.value.unshift(post);
    return post;
  }

  async function updatePost(id, data) {
    const updated = await postsApi.update(id, data);
    list.value = list.value.map(p => p.id === id ? updated : p);
    delete detailCache.value[updated.slug];
    delete detailCache.value[id];
    return updated;
  }

  async function deletePost(id) {
    await postsApi.delete(id);
    list.value = list.value.filter(p => p.id !== id);
  }

  // Optimistic like
  async function toggleLike(post) {
    const oldLiked = post.liked;
    const oldLikes = post.likes;

    post.liked = !post.liked;
    post.likes += post.liked ? 1 : -1;

    try {
      if (post.liked) {
        await postsApi.like(post.id);
      } else {
        await postsApi.unlike(post.id);
      }
    } catch (e) {
      // Rollback
      post.liked = oldLiked;
      post.likes = oldLikes;
      throw e;
    }
  }

  function setPage(p) { currentPage.value = p; fetchList(); }
  function setSearch(q) { searchQuery.value = q; currentPage.value = 1; fetchList(); }
  function setTag(t) { tag.value = t; currentPage.value = 1; fetchList(); }

  return {
    list, detailCache, currentPage, pageSize, totalPosts,
    searchQuery, tag, loading, error, totalPages,
    fetchList, fetchDetail, createPost, updatePost, deletePost, toggleLike,
    setPage, setSearch, setTag,
  };
});
```

### 2. Comments store

`src/stores/comments.js`:

```javascript
import { defineStore } from 'pinia';
import { ref } from 'vue';
import { commentsApi } from '@/api/comments';

export const useCommentsStore = defineStore('comments', () => {
  const items = ref([]);
  const loading = ref(false);

  async function fetchByPost(postId) {
    loading.value = true;
    try {
      items.value = await commentsApi.byPost(postId);
    } finally {
      loading.value = false;
    }
  }

  async function addComment(postId, content) {
    const comment = await commentsApi.create(postId, content);
    items.value.push(comment);
    return comment;
  }

  async function deleteComment(id) {
    await commentsApi.delete(id);
    items.value = items.value.filter(c => c.id !== id);
  }

  return { items, loading, fetchByPost, addComment, deleteComment };
});
```

### 3. PostListView

`src/views/PostListView.vue`:

```vue
<script setup>
import { onMounted, watch, ref } from 'vue';
import { storeToRefs } from 'pinia';
import { useRoute, useRouter } from 'vue-router';
import { usePostsStore } from '@/stores/posts';
import PostCard from '@/components/PostCard.vue';
import BaseSpinner from '@/components/BaseSpinner.vue';

const route = useRoute();
const router = useRouter();
const store = usePostsStore();
const { list, loading, error, currentPage, totalPages, searchQuery, tag } = storeToRefs(store);

const searchInput = ref(route.query.q || '');

// Sync URL → store
watch(() => route.query, (q) => {
  store.searchQuery = q.q || '';
  store.tag = q.tag || '';
  store.currentPage = Number(q.page) || 1;
  store.fetchList();
}, { immediate: true });

function applySearch() {
  router.push({ query: { ...route.query, q: searchInput.value || undefined, page: 1 } });
}

function setTag(t) {
  router.push({ query: { ...route.query, tag: t || undefined, page: 1 } });
}

function goToPage(p) {
  if (p < 1 || p > totalPages.value) return;
  router.push({ query: { ...route.query, page: p } });
}
</script>

<template>
  <div>
    <h1 class="text-3xl font-bold mb-6">📚 Bài viết</h1>

    <!-- Filters -->
    <div class="flex gap-3 mb-6 flex-wrap">
      <div class="flex-1 min-w-[200px]">
        <input
          v-model="searchInput"
          @keyup.enter="applySearch"
          placeholder="🔍 Tìm bài viết..."
          class="input"
        />
      </div>
      <button @click="applySearch" class="btn btn-primary">Tìm</button>
    </div>

    <!-- Active filters -->
    <div v-if="tag || searchQuery" class="flex gap-2 mb-4">
      <span v-if="searchQuery" class="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-sm">
        Search: "{{ searchQuery }}"
        <button @click="$router.push({ query: { ...$route.query, q: undefined } })" class="ml-2">×</button>
      </span>
      <span v-if="tag" class="bg-green-100 text-green-800 px-3 py-1 rounded-full text-sm">
        Tag: {{ tag }}
        <button @click="setTag('')" class="ml-2">×</button>
      </span>
    </div>

    <!-- States -->
    <BaseSpinner v-if="loading" />

    <p v-else-if="error" class="text-red-500 bg-red-50 p-4 rounded">
      ❌ {{ error }}
      <button @click="store.fetchList()" class="ml-2 underline">Retry</button>
    </p>

    <div v-else-if="list.length === 0" class="text-center py-12 text-gray-500">
      📭 Không có bài viết nào.
    </div>

    <!-- Posts grid -->
    <div v-else class="grid gap-4 md:grid-cols-2">
      <PostCard
        v-for="post in list"
        :key="post.id"
        :post="post"
        @tag-click="setTag"
      />
    </div>

    <!-- Pagination -->
    <nav v-if="totalPages > 1" class="flex justify-center items-center gap-2 mt-8">
      <button
        @click="goToPage(currentPage - 1)"
        :disabled="currentPage <= 1"
        class="btn btn-secondary"
      >← Trước</button>

      <button
        v-for="p in totalPages"
        :key="p"
        @click="goToPage(p)"
        :class="['px-3 py-1 rounded', currentPage === p ? 'bg-blue-600 text-white' : 'bg-white border']"
      >{{ p }}</button>

      <button
        @click="goToPage(currentPage + 1)"
        :disabled="currentPage >= totalPages"
        class="btn btn-secondary"
      >Sau →</button>
    </nav>
  </div>
</template>
```

### 4. PostCard component

`src/components/PostCard.vue`:

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useAuthStore } from '@/stores/auth';
import { usePostsStore } from '@/stores/posts';
import { timeAgo, truncate } from '@/utils/format';

defineProps({ post: Object });
defineEmits(['tag-click']);

const { isLoggedIn } = storeToRefs(useAuthStore());
const postsStore = usePostsStore();

async function handleLike(post) {
  if (!isLoggedIn.value) return;
  try {
    await postsStore.toggleLike(post);
  } catch (e) {
    console.error(e);
  }
}
</script>

<template>
  <article class="card hover:shadow-md transition">
    <RouterLink :to="{ name: 'post-detail', params: { slug: post.slug } }" class="block">
      <img
        v-if="post.coverImage"
        :src="post.coverImage"
        :alt="post.title"
        class="w-full h-48 object-cover rounded mb-3"
      />
      <h2 class="text-xl font-bold mb-2 hover:text-blue-600">{{ post.title }}</h2>
      <p class="text-gray-600 text-sm mb-3">{{ truncate(post.excerpt || post.body, 120) }}</p>
    </RouterLink>

    <div class="flex items-center gap-3 text-sm text-gray-500">
      <span>👤 {{ post.author?.name || 'Anonymous' }}</span>
      <span>·</span>
      <span>{{ timeAgo(post.createdAt) }}</span>
    </div>

    <div class="flex items-center justify-between mt-3 pt-3 border-t">
      <div class="flex gap-2">
        <button
          v-for="t in post.tags"
          :key="t"
          @click="$emit('tag-click', t)"
          class="text-xs bg-gray-100 px-2 py-1 rounded hover:bg-blue-100"
        >#{{ t }}</button>
      </div>

      <button
        @click="handleLike(post)"
        :disabled="!isLoggedIn"
        :class="['flex items-center gap-1 text-sm', post.liked ? 'text-red-500' : 'text-gray-500']"
      >
        {{ post.liked ? '❤' : '🤍' }} {{ post.likes || 0 }}
      </button>
    </div>
  </article>
</template>
```

### 5. PostDetailView

`src/views/PostDetailView.vue`:

```vue
<script setup>
import { ref, watch } from 'vue';
import { storeToRefs } from 'pinia';
import { usePostsStore } from '@/stores/posts';
import { useCommentsStore } from '@/stores/comments';
import { useAuthStore } from '@/stores/auth';
import { useNotificationStore } from '@/stores/notifications';
import { formatDate, timeAgo } from '@/utils/format';
import BaseSpinner from '@/components/BaseSpinner.vue';
import CommentForm from '@/components/CommentForm.vue';

const props = defineProps({ slug: String });

const postsStore = usePostsStore();
const commentsStore = useCommentsStore();
const { isLoggedIn, user } = storeToRefs(useAuthStore());
const notify = useNotificationStore();

const post = ref(null);
const loading = ref(false);
const error = ref(null);

const { items: comments, loading: commentsLoading } = storeToRefs(commentsStore);

watch(() => props.slug, async (slug) => {
  if (!slug) return;
  loading.value = true;
  error.value = null;
  try {
    post.value = await postsStore.fetchDetail(slug);
    if (post.value) {
      commentsStore.fetchByPost(post.value.id);
    }
  } catch (e) {
    error.value = e.response?.status === 404
      ? 'Bài viết không tồn tại'
      : e.message;
  } finally {
    loading.value = false;
  }
}, { immediate: true });

async function handleLike() {
  if (!isLoggedIn.value) {
    notify.warning('Cần đăng nhập để like');
    return;
  }
  try {
    await postsStore.toggleLike(post.value);
  } catch (e) {
    notify.error('Lỗi: ' + e.message);
  }
}

async function handleAddComment(content) {
  try {
    await commentsStore.addComment(post.value.id, content);
    notify.success('Đã đăng comment');
  } catch (e) {
    notify.error('Không đăng được comment');
  }
}

async function handleDeleteComment(id) {
  if (!confirm('Xóa comment?')) return;
  try {
    await commentsStore.deleteComment(id);
    notify.success('Đã xóa');
  } catch (e) {
    notify.error('Lỗi: ' + e.message);
  }
}
</script>

<template>
  <BaseSpinner v-if="loading" />

  <div v-else-if="error" class="text-center py-12">
    <p class="text-red-500 text-lg mb-4">{{ error }}</p>
    <RouterLink :to="{ name: 'posts' }" class="btn btn-primary">← Về danh sách</RouterLink>
  </div>

  <article v-else-if="post" class="max-w-3xl mx-auto">
    <RouterLink :to="{ name: 'posts' }" class="text-blue-600 hover:underline">
      ← Về danh sách
    </RouterLink>

    <h1 class="text-4xl font-bold mt-4 mb-4">{{ post.title }}</h1>

    <div class="flex items-center gap-3 text-sm text-gray-500 mb-6">
      <span>👤 {{ post.author?.name }}</span>
      <span>·</span>
      <span>📅 {{ formatDate(post.createdAt) }}</span>
      <span v-if="post.updatedAt !== post.createdAt">·</span>
      <span v-if="post.updatedAt !== post.createdAt">Cập nhật {{ timeAgo(post.updatedAt) }}</span>
    </div>

    <img
      v-if="post.coverImage"
      :src="post.coverImage"
      :alt="post.title"
      class="w-full rounded-lg mb-6"
    />

    <!-- Content - dùng v-html cho HTML từ markdown (sanitized server-side) -->
    <div class="prose max-w-none mb-8" v-html="post.body"></div>

    <!-- Tags -->
    <div class="flex gap-2 mb-6 flex-wrap">
      <RouterLink
        v-for="t in post.tags"
        :key="t"
        :to="{ name: 'posts', query: { tag: t } }"
        class="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-sm hover:bg-blue-200"
      >#{{ t }}</RouterLink>
    </div>

    <!-- Like button -->
    <button
      @click="handleLike"
      :disabled="!isLoggedIn"
      :class="['btn flex items-center gap-2', post.liked ? 'btn-danger' : 'btn-secondary']"
    >
      {{ post.liked ? '❤' : '🤍' }} {{ post.likes || 0 }} likes
    </button>

    <hr class="my-8" />

    <!-- Comments -->
    <section>
      <h2 class="text-2xl font-bold mb-4">💬 Bình luận ({{ comments.length }})</h2>

      <CommentForm v-if="isLoggedIn" @submit="handleAddComment" />
      <p v-else class="text-gray-500 mb-6">
        <RouterLink :to="{ name: 'login' }" class="text-blue-600 underline">Đăng nhập</RouterLink>
        để bình luận.
      </p>

      <BaseSpinner v-if="commentsLoading" />

      <div v-else-if="comments.length === 0" class="text-gray-500 text-center py-4">
        Chưa có bình luận nào. Hãy là người đầu tiên!
      </div>

      <ul v-else class="space-y-4">
        <li v-for="c in comments" :key="c.id" class="card">
          <div class="flex items-start justify-between">
            <div>
              <strong>{{ c.author?.name || 'Anonymous' }}</strong>
              <span class="text-sm text-gray-500 ml-2">{{ timeAgo(c.createdAt) }}</span>
              <p class="mt-2 whitespace-pre-wrap">{{ c.content }}</p>
            </div>
            <button
              v-if="c.author?.id === user?.id"
              @click="handleDeleteComment(c.id)"
              class="text-red-500 hover:underline text-sm"
            >Xóa</button>
          </div>
        </li>
      </ul>
    </section>
  </article>
</template>
```

### 6. CommentForm

`src/components/CommentForm.vue`:

```vue
<script setup>
import { ref } from 'vue';

const emit = defineEmits(['submit']);
const content = ref('');
const submitting = ref(false);

async function handleSubmit() {
  if (!content.value.trim()) return;
  submitting.value = true;
  try {
    await emit('submit', content.value);
    content.value = '';
  } finally {
    submitting.value = false;
  }
}
</script>

<template>
  <form @submit.prevent="handleSubmit" class="mb-6">
    <textarea
      v-model="content"
      class="input mb-2"
      rows="3"
      placeholder="Viết bình luận..."
      required
    />
    <button
      type="submit"
      :disabled="submitting || !content.trim()"
      class="btn btn-primary"
    >
      {{ submitting ? 'Đang gửi...' : 'Gửi bình luận' }}
    </button>
  </form>
</template>
```

### 7. Admin Posts list

`src/views/admin/AdminPosts.vue`:

```vue
<script setup>
import { onMounted } from 'vue';
import { storeToRefs } from 'pinia';
import { useRouter } from 'vue-router';
import { usePostsStore } from '@/stores/posts';
import { useNotificationStore } from '@/stores/notifications';
import { formatDate } from '@/utils/format';
import BaseSpinner from '@/components/BaseSpinner.vue';

const router = useRouter();
const store = usePostsStore();
const notify = useNotificationStore();

const { list, loading } = storeToRefs(store);

onMounted(() => store.fetchList());

async function handleDelete(post) {
  if (!confirm(`Xóa "${post.title}"?`)) return;
  try {
    await store.deletePost(post.id);
    notify.success('Đã xóa');
  } catch (e) {
    notify.error('Lỗi: ' + e.message);
  }
}
</script>

<template>
  <div>
    <div class="flex justify-between items-center mb-6">
      <h1 class="text-3xl font-bold">📝 Quản lý bài viết</h1>
      <RouterLink :to="{ name: 'admin-post-new' }" class="btn btn-primary">
        + Tạo bài mới
      </RouterLink>
    </div>

    <BaseSpinner v-if="loading" />

    <table v-else class="w-full bg-white rounded-lg shadow">
      <thead>
        <tr class="bg-gray-100">
          <th class="px-4 py-3 text-left">Title</th>
          <th class="px-4 py-3 text-left">Author</th>
          <th class="px-4 py-3 text-left">Date</th>
          <th class="px-4 py-3 text-left">Stats</th>
          <th class="px-4 py-3"></th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="post in list" :key="post.id" class="border-t hover:bg-gray-50">
          <td class="px-4 py-3 font-medium">
            <RouterLink :to="{ name: 'post-detail', params: { slug: post.slug } }" class="hover:underline">
              {{ post.title }}
            </RouterLink>
          </td>
          <td class="px-4 py-3 text-sm">{{ post.author?.name }}</td>
          <td class="px-4 py-3 text-sm">{{ formatDate(post.createdAt) }}</td>
          <td class="px-4 py-3 text-sm">❤ {{ post.likes || 0 }} · 💬 {{ post.commentsCount || 0 }}</td>
          <td class="px-4 py-3">
            <RouterLink
              :to="{ name: 'admin-post-edit', params: { id: post.id } }"
              class="text-blue-600 hover:underline mr-3 text-sm"
            >Sửa</RouterLink>
            <button @click="handleDelete(post)" class="text-red-600 hover:underline text-sm">
              Xóa
            </button>
          </td>
        </tr>
      </tbody>
    </table>

    <p v-if="list.length === 0 && !loading" class="text-center py-12 text-gray-500">
      Chưa có bài viết. <RouterLink :to="{ name: 'admin-post-new' }" class="text-blue-600 underline">Tạo bài đầu tiên</RouterLink>
    </p>
  </div>
</template>
```

### 8. PostEditor

`src/views/admin/PostEditor.vue`:

```vue
<script setup>
import { ref, watch, computed } from 'vue';
import { useRouter } from 'vue-router';
import { usePostsStore } from '@/stores/posts';
import { useNotificationStore } from '@/stores/notifications';
import BaseSpinner from '@/components/BaseSpinner.vue';

const props = defineProps({ id: String });

const router = useRouter();
const store = usePostsStore();
const notify = useNotificationStore();

const isEdit = computed(() => !!props.id);

const form = ref({
  title: '',
  slug: '',
  excerpt: '',
  body: '',
  coverImage: '',
  tags: [],
});

const tagsInput = ref('');
const loading = ref(false);
const saving = ref(false);
const errors = ref({});

// Auto-generate slug from title
watch(() => form.value.title, (title) => {
  if (!isEdit.value && title) {
    form.value.slug = title
      .toLowerCase()
      .normalize('NFD')
      .replace(/[̀-ͯ]/g, '')
      .replace(/[đĐ]/g, 'd')
      .replace(/[^a-z0-9]+/g, '-')
      .replace(/^-+|-+$/g, '');
  }
});

// Load existing post when editing
watch(() => props.id, async (id) => {
  if (!id) return;
  loading.value = true;
  try {
    const post = await store.fetchDetail(id);
    if (post) {
      form.value = { ...post };
      tagsInput.value = post.tags?.join(', ') || '';
    }
  } catch (e) {
    notify.error('Không tải được bài viết');
    router.push({ name: 'admin-posts' });
  } finally {
    loading.value = false;
  }
}, { immediate: true });

async function handleSubmit() {
  saving.value = true;
  errors.value = {};

  // Parse tags
  form.value.tags = tagsInput.value
    .split(',')
    .map(t => t.trim())
    .filter(Boolean);

  try {
    if (isEdit.value) {
      await store.updatePost(props.id, form.value);
      notify.success('Đã cập nhật');
    } else {
      await store.createPost(form.value);
      notify.success('Đã tạo bài mới');
    }
    router.push({ name: 'admin-posts' });
  } catch (e) {
    const data = e.response?.data;
    if (data?.errors) {
      for (const [k, v] of Object.entries(data.errors)) {
        errors.value[k.toLowerCase()] = v[0];
      }
    } else {
      notify.error(data?.message || 'Lỗi: ' + e.message);
    }
  } finally {
    saving.value = false;
  }
}
</script>

<template>
  <div>
    <h1 class="text-3xl font-bold mb-6">
      {{ isEdit ? '✏ Sửa bài viết' : '➕ Tạo bài mới' }}
    </h1>

    <BaseSpinner v-if="loading" />

    <form v-else @submit.prevent="handleSubmit" class="card space-y-4">
      <div>
        <label class="block text-sm font-medium mb-1">Title *</label>
        <input
          v-model="form.title"
          required
          class="input"
          :class="{ 'border-red-500': errors.title }"
        />
        <p v-if="errors.title" class="text-red-500 text-sm mt-1">{{ errors.title }}</p>
      </div>

      <div>
        <label class="block text-sm font-medium mb-1">Slug</label>
        <input v-model="form.slug" class="input" />
        <p class="text-xs text-gray-500 mt-1">URL: /posts/{{ form.slug || '...' }}</p>
      </div>

      <div>
        <label class="block text-sm font-medium mb-1">Ảnh cover (URL)</label>
        <input v-model="form.coverImage" type="url" class="input" placeholder="https://..." />
      </div>

      <div>
        <label class="block text-sm font-medium mb-1">Tóm tắt</label>
        <textarea
          v-model="form.excerpt"
          class="input"
          rows="2"
          maxlength="200"
        />
        <p class="text-xs text-gray-500 mt-1">{{ 200 - (form.excerpt?.length || 0) }} ký tự còn lại</p>
      </div>

      <div>
        <label class="block text-sm font-medium mb-1">Nội dung *</label>
        <textarea
          v-model="form.body"
          required
          class="input font-mono"
          rows="12"
          placeholder="Hỗ trợ HTML hoặc markdown..."
        />
      </div>

      <div>
        <label class="block text-sm font-medium mb-1">Tags (cách nhau bởi dấu phẩy)</label>
        <input
          v-model="tagsInput"
          class="input"
          placeholder="vue, javascript, tutorial"
        />
      </div>

      <div class="flex gap-2 pt-2">
        <button type="submit" :disabled="saving" class="btn btn-primary">
          {{ saving ? 'Đang lưu...' : (isEdit ? '💾 Cập nhật' : '➕ Tạo bài') }}
        </button>
        <RouterLink :to="{ name: 'admin-posts' }" class="btn btn-secondary">
          Hủy
        </RouterLink>
      </div>
    </form>
  </div>
</template>
```

### 9. BaseSpinner

`src/components/BaseSpinner.vue`:

```vue
<template>
  <div class="flex justify-center items-center py-12">
    <div class="animate-spin rounded-full h-12 w-12 border-4 border-gray-200 border-t-blue-600"></div>
  </div>
</template>
```

### 10. AdminDashboard

`src/views/admin/AdminDashboard.vue`:

```vue
<script setup>
import { ref, onMounted, computed } from 'vue';
import { usePostsStore } from '@/stores/posts';

const store = usePostsStore();
const stats = ref({ posts: 0, totalLikes: 0, totalComments: 0 });

onMounted(async () => {
  await store.fetchList();
  stats.value.posts = store.totalPosts;
  stats.value.totalLikes = store.list.reduce((s, p) => s + (p.likes || 0), 0);
  stats.value.totalComments = store.list.reduce((s, p) => s + (p.commentsCount || 0), 0);
});
</script>

<template>
  <div>
    <h1 class="text-3xl font-bold mb-6">📊 Dashboard</h1>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
      <div class="card text-center">
        <div class="text-4xl mb-2">📝</div>
        <p class="text-3xl font-bold">{{ stats.posts }}</p>
        <p class="text-gray-500">Bài viết</p>
      </div>
      <div class="card text-center">
        <div class="text-4xl mb-2">❤</div>
        <p class="text-3xl font-bold">{{ stats.totalLikes }}</p>
        <p class="text-gray-500">Total likes</p>
      </div>
      <div class="card text-center">
        <div class="text-4xl mb-2">💬</div>
        <p class="text-3xl font-bold">{{ stats.totalComments }}</p>
        <p class="text-gray-500">Total comments</p>
      </div>
    </div>

    <div class="card">
      <h2 class="text-xl font-bold mb-4">Quick actions</h2>
      <div class="flex gap-2">
        <RouterLink :to="{ name: 'admin-post-new' }" class="btn btn-primary">
          + Tạo bài mới
        </RouterLink>
        <RouterLink :to="{ name: 'admin-posts' }" class="btn btn-secondary">
          Xem tất cả bài
        </RouterLink>
      </div>
    </div>
  </div>
</template>
```

### 11. HomeView nâng cấp

`src/views/HomeView.vue`:

```vue
<script setup>
import { ref, onMounted } from 'vue';
import { postsApi } from '@/api/posts';
import PostCard from '@/components/PostCard.vue';
import BaseSpinner from '@/components/BaseSpinner.vue';

const featured = ref([]);
const loading = ref(true);

onMounted(async () => {
  try {
    const result = await postsApi.list({ pageSize: 3, featured: true });
    featured.value = result.items;
  } catch (e) {
    console.error(e);
  } finally {
    loading.value = false;
  }
});
</script>

<template>
  <section>
    <!-- Hero -->
    <div class="text-center py-12">
      <h1 class="text-5xl font-bold mb-4">📝 VHEC Blog</h1>
      <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">
        Blog về Vue 3, .NET, và full-stack development cho developer Việt Nam.
      </p>
      <RouterLink :to="{ name: 'posts' }" class="btn btn-primary text-lg">
        Khám phá bài viết →
      </RouterLink>
    </div>

    <!-- Featured -->
    <h2 class="text-2xl font-bold mb-4">⭐ Bài viết nổi bật</h2>

    <BaseSpinner v-if="loading" />

    <div v-else class="grid gap-4 md:grid-cols-3">
      <PostCard v-for="p in featured" :key="p.id" :post="p" />
    </div>

    <div class="text-center mt-8">
      <RouterLink :to="{ name: 'posts' }" class="btn btn-secondary">
        Xem tất cả bài →
      </RouterLink>
    </div>
  </section>
</template>
```

## Mô tả & Giải thích

### URL is source of truth

Tất cả filters trong PostListView (search, tag, page) đều **lưu vào URL query**. Khi reload trang → state khôi phục từ URL. Khi share URL → người khác mở thấy same state.

### Optimistic update

`toggleLike` cập nhật UI **ngay** trước khi nhận response API. Nếu fail → rollback. UX feel instant.

### Cache detail page

`detailCache` lưu post đã fetch. Quay lại post đó không re-fetch. Cần invalidate khi update/delete (đã code).

### Slug vs ID

URL dùng `slug` (text dễ đọc, SEO-friendly):
```
/posts/hello-vue-3
```

Thay vì:
```
/posts/42
```

API cần handle cả 2 hoặc dùng slug làm primary identifier.

### Markdown vs HTML

`v-html="post.body"` render HTML thô. Nếu user submit content → cần sanitize (DOMPurify) tránh XSS:

```javascript
import DOMPurify from 'dompurify';
const safeBody = computed(() => DOMPurify.sanitize(post.body));
```

Hoặc dùng markdown:

```bash
npm install marked dompurify
```

```javascript
import { marked } from 'marked';
import DOMPurify from 'dompurify';

const renderedBody = computed(() =>
  DOMPurify.sanitize(marked(post.body))
);
```

## Code mẫu — Pattern hữu ích

### Infinite scroll thay pagination

```vue
<script setup>
import { ref, onMounted } from 'vue';

const items = ref([]);
const loading = ref(false);
const hasMore = ref(true);
const page = ref(1);

async function loadMore() {
  if (loading.value || !hasMore.value) return;
  loading.value = true;
  const result = await postsApi.list({ page: page.value });
  items.value.push(...result.items);
  hasMore.value = result.items.length === result.pageSize;
  page.value++;
  loading.value = false;
}

// IntersectionObserver
const sentinel = ref(null);
onMounted(() => {
  const observer = new IntersectionObserver(([entry]) => {
    if (entry.isIntersecting) loadMore();
  });
  observer.observe(sentinel.value);
});

loadMore();
</script>

<template>
  <PostCard v-for="p in items" :key="p.id" :post="p" />
  <div ref="sentinel">
    <BaseSpinner v-if="loading" />
    <p v-else-if="!hasMore">Đã hết bài.</p>
  </div>
</template>
```

### Skeleton loading

```vue
<template>
  <div v-if="loading" class="grid grid-cols-3 gap-4">
    <div v-for="i in 6" :key="i" class="card animate-pulse">
      <div class="h-48 bg-gray-200 rounded mb-2"></div>
      <div class="h-4 bg-gray-200 rounded w-3/4 mb-2"></div>
      <div class="h-4 bg-gray-200 rounded w-1/2"></div>
    </div>
  </div>
</template>
```

UX tốt hơn spinner.

## Thực hành

### Bài 1 — Implement đầy đủ Blog App (~90 phút)

Hoàn thành toàn bộ project với code mẫu trong bài. Test các scenario:

**Visitor flow**:
- Mở Home → click "Khám phá" → PostListView.
- Search "vue" → URL `?q=vue` → list filter.
- Click tag → URL `?tag=tutorial` → list filter.
- Click 1 post → PostDetailView.
- Comments hiện. Login required → cần đăng nhập.

**User flow**:
- Register account.
- Login.
- Comment 1 post.
- Like / unlike post (optimistic update).
- Xóa comment của mình.

**Admin flow**:
- Login admin.
- Vào `/admin` → AdminLayout.
- Dashboard hiện stats.
- AdminPosts → CRUD bài viết.
- PostEditor → tạo bài mới với title, slug, body, tags.
- Sửa bài cũ.
- Delete bài.

### Bài 2 — Thêm features (~60 phút)

- **Search highlight**: trong PostCard, highlight search keyword.
- **Bookmark**: store `useBookmarksStore` với array ids, persist. Trang `/bookmarks` hiển thị.
- **Print mode**: CSS `@media print` cho PostDetailView (ẩn nav, header).
- **Share buttons**: Copy URL, Facebook, Twitter.
- **Reading time**: estimate dựa trên word count.

### Bài 3 — Optimizations (optional)

- **Image lazy loading**: `<img loading="lazy">`.
- **Code splitting**: tất cả route lazy load (đã làm).
- **Skeleton loader**: thay spinner.
- **Infinite scroll** trên PostListView.

## Tự kiểm tra

- [ ] Tôi build được PostListView với filter/search/pagination URL-driven.
- [ ] Tôi build được PostDetailView với comments.
- [ ] Tôi implement optimistic like.
- [ ] Tôi build PostEditor cho admin với validation.
- [ ] Tôi connect tất cả với API qua axios.
- [ ] Tôi handle các state: loading, error, empty.

## Tham khảo

- Real-world Vue example: <https://github.com/gothinkster/vue-realworld-example-app>
- Vue patterns: <https://www.patterns.dev/vue>

---

⬅ [Bài 4: Blog App phần 1](./04-project-blog-app-phan-1-setup.md) &nbsp;|&nbsp; ➡ [Bài 6: Build production & deploy](./06-build-production-va-deploy.md)
