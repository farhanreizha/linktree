<script lang="ts">
  let { title, url, icon = null } = $props();
</script>

<a href={url} target="_blank" rel="noopener noreferrer" class="link-item glass-panel interactive">
  {#if icon}
    <span class="icon">{@html icon}</span>
  {/if}
  <span class="title">{title}</span>
</a>

<style>
  .link-item {
    text-decoration: none;
    color: var(--color-text-primary);
    padding: var(--space-2) var(--space-3);
    position: relative;
    overflow: hidden;
    margin-bottom: var(--space-2);
  }

  .title {
    font-weight: 500;
    font-size: 1.1rem;
    text-align: center;
    width: 100%;
  }

  .icon {
    position: absolute;
    left: var(--space-3);
    width: 24px;
    height: 24px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
</style>
