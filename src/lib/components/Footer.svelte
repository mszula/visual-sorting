<script lang="ts">
  import { trackEvent } from '../umami';

  const handleGitHubClick = () => {
    trackEvent('external-link', { destination: 'github-profile' });
  };

  const handleDx9Click = () => {
    trackEvent('external-link', { destination: 'dx9' });
  };

  const handleDiscordClick = () => {
    trackEvent('external-link', { destination: 'discord' });
  };
</script>

<footer class="footer items-center p-4 bg-base-200">
  <aside class="items-center grid-flow-col">
    <p class="text-xs lg:text-sm">
      Built with ☕️ and ❤️ by <a
        class="link"
        href="https://github.com/mszula"
        target="_blank"
        on:click={handleGitHubClick}>mszula</a
      >
      using Svelte. More at <a
        class="link"
        href="https://dx9.eu/"
        target="_blank"
        on:click={handleDx9Click}>dx9.eu</a
      >, chat on <a
        class="link"
        href="https://discord.dx9.eu/"
        target="_blank"
        on:click={handleDiscordClick}>Discord</a
      >.
      <span class="text-xs opacity-30"
        >Version: {import.meta.env.VITE_GIT_COMMIT_REF}</span
      >
    </p>
  </aside>
</footer>
