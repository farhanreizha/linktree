<script lang="ts">
  import '../app.css';
  let { children } = $props();
</script>

<main class="mobile-container">
  {@render children()}
</main>
