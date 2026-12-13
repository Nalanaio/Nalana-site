<script>
  import { onMount } from 'svelte';
  import * as env from '$app/env/public';
  import { auth } from '#lib/stores/auth.js';
  import { browserStorage, readChoice, CONSENT_KEY } from '#lib/analytics/consent.js';
  import { createPosthogAnalytics } from '#lib/analytics/posthog.js';
  import { safeNextPath } from '#lib/billing/client.js';

  onMount(() => {
    let next;
    try {
      next = safeNextPath(window.sessionStorage.getItem('nalana_login_next'));
      window.sessionStorage.removeItem('nalana_login_next');
      if (next && (new URL(next, window.location.origin).origin !== window.location.origin || /@|%(?:25)*40/i.test(next))) next = null;
    } catch { next = null; }
    const choice = readChoice(browserStorage(window));
    const id = auth.current.user?.id;
    if (!next || !auth.current.token || !id || !choice.usage || env.PUBLIC_NALANA_VENDOR_ANALYTICS_ENABLED !== 'true') {
      window.location.replace(next || '/account');
      return;
    }
    const posthog = createPosthogAnalytics({ window, key: env.PUBLIC_NALANA_POSTHOG_KEY || undefined,
      host: env.PUBLIC_NALANA_POSTHOG_HOST || undefined });
    let finished = false;
    const done = () => {
      if (finished) return;
      finished = true;
      window.location.replace(next);
    };
    const timer = setTimeout(done, 1200);
    const revoke = event => {
      if (event.key !== CONSENT_KEY && event.key !== null) return;
      const current = readChoice(browserStorage(window));
      if (current.usage) return;
      void posthog.update({ choice: current, enabled: false });
      done();
    };
    window.addEventListener('storage', revoke);
    void posthog.update({ choice, enabled: true });
    void posthog.syncAccount(id).then(done, done);
    return () => { clearTimeout(timer); window.removeEventListener('storage', revoke); };
  });
</script>

<svelte:head><title>Signed in — Nalana</title><meta name="robots" content="noindex" /></svelte:head>
<main aria-live="polite">Opening your account…</main>
