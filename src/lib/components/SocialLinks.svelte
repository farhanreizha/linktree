<script lang="ts">
  type SocialLink = {
    url: string;
    icon: string;
    label: string;
  };

  let { links = [] }: { links: SocialLink[] } = $props();
</script>

<nav class="social-links">
  {#each links as link}
    <a 
      href={link.url} 
      target="_blank" 
      rel="noopener noreferrer" 
      class="social-icon interactive"
      aria-label={link.label}
    >
      <span class="sr-only">{link.label}</span>
      {@html link.icon}
    </a>
  {/each}
</nav>

<style>
  .social-links {
    display: flex;
    justify-content: center;
    gap: var(--space-2);
    margin-top: var(--space-4);
    flex-wrap: wrap;
  }

  .social-icon {
    width: var(--touch-target-min);
    height: var(--touch-target-min);
    border-radius: 50%;
    background: var(--glass-bg);
    border: 1px solid var(--glass-border);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    color: var(--color-text-primary);
    text-decoration: none;
  }

  .social-icon :global(svg) {
    width: 24px;
    height: 24px;
    fill: currentColor;
  }
</style>
