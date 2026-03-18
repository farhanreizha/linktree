<script lang="ts">
  let { 
    name = 'Your Name', 
    bio = 'Your bio goes here. Keep it short and sweet.', 
    avatarUrl = 'https://ui-avatars.com/api/?name=Your+Name&background=random' 
  } = $props();
</script>

<header class="profile-header">
  <div class="avatar-container">
    <img src={avatarUrl} alt="{name}'s Avatar" class="avatar" />
  </div>
  <h1 class="name">{name}</h1>
  <p class="bio">{bio}</p>
</header>

<style>
  .profile-header {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    margin-top: var(--space-4);
    margin-bottom: var(--space-4);
    animation: fade-in-up 0.6s var(--transition-easing);
  }

  .avatar-container {
    width: 96px;
    height: 96px;
    border-radius: 50%;
    padding: 4px;
    background: var(--glass-bg);
    border: 1px solid var(--glass-border);
    margin-bottom: var(--space-2);
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  }

  .avatar {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    object-fit: cover;
  }

  .name {
    font-size: 1.5rem;
    font-weight: 700;
    margin-bottom: var(--space-1);
    letter-spacing: -0.02em;
  }

  .bio {
    font-size: 1rem;
    color: var(--color-text-secondary);
    max-width: 80%;
    line-height: var(--line-height-base);
  }

  @keyframes fade-in-up {
    from {
      opacity: 0;
      transform: translateY(20px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
</style>
