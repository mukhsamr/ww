<script lang="ts">
  import { onMount } from 'svelte';

  const roles = ['Villager', 'Werewolf', 'Seer', 'Doctor', 'Hunter', 'Witch', 'Bodyguard'];
  const draftKey = 'werewolf-moderator-draft';
  type Player = { name: string; role: string };

  let players = $state<Player[]>(Array.from({ length: 6 }, () => ({ name: '', role: '' })));
  let enabledRoles = $state(roles.slice(0, 4));
  let count = $state<number | undefined>(6);
  let pastedNames = $state('');
  let message = $state('');
  let ready = $state(false);
  let showSummary = $state(false);
  const assigned = $derived(players.filter(({ name, role }) => name.trim() && role).length);

  onMount(() => {
    try {
      const saved = localStorage.getItem(draftKey);
      if (saved) {
        const draft = JSON.parse(saved);
        players = draft.players;
        enabledRoles = draft.enabledRoles;
        count = players.length;
      }
    } catch {
      message = 'Draf sebelumnya tidak bisa dimuat.';
    }
    ready = true;
  });

  $effect(() => {
    if (!ready) return;
    const draft = JSON.stringify({ players, enabledRoles });
    try {
      localStorage.setItem(draftKey, draft);
    } catch {
      message = 'Browser tidak bisa menyimpan draf.';
    }
  });

  function resize() {
    if (count === undefined || !Number.isInteger(count) || count < 1 || count > 50) {
      count = players.length;
      message = 'Masukkan jumlah pemain antara 1 dan 50.';
      return;
    }

    const nextCount = count;
    if (players.slice(nextCount).some(({ name, role }) => name.trim() || role)
      && !confirm('Hapus pemain dari baris terakhir beserta role mereka?')) {
      count = players.length;
      return;
    }
    players = Array.from({ length: nextCount }, (_, i) => players[i] ?? { name: '', role: '' });
    message = '';
  }

  function toggleRole(role: string) {
    if (enabledRoles.includes(role)) {
      if (players.some((player) => player.role === role)
        && !confirm('Hapus role ini dari semua pemain yang memakainya?')) return;
      players = players.map((player) => player.role === role ? { ...player, role: '' } : player);
      enabledRoles = enabledRoles.filter((item) => item !== role);
    } else {
      enabledRoles = roles.filter((item) => item === role || enabledRoles.includes(item));
    }
  }

  function importNames() {
    const names = pastedNames.split(/\r?\n/).map((name) => name.trim()).filter(Boolean);
    if (names.length !== players.length) {
      message = `Ditemukan ${names.length} nama. Masukkan ${players.length} nama, satu per baris.`;
      return;
    }
    if (players.some(({ name, role }, i) => (name.trim() || role) && name.trim() !== names[i])
      && !confirm('Ganti daftar nama? Role akan dihapus dari baris yang namanya berubah.')) return;
    players = players.map((player, i) => ({
      name: names[i],
      role: player.name.trim() === names[i] ? player.role : ''
    }));
    pastedNames = '';
    message = '';
  }
</script>

<svelte:head>
  <title>Werewolf Moderator</title>
  <meta name="description" content="Siapkan daftar pemain dan catat role dari kartu fisik." />
</svelte:head>

<main>
  <header>
    <p class="eyebrow">PANEL MODERATOR</p>
    <h1>Werewolf</h1>
    <p>Siapkan pemain dan catat role sesuai kartu yang mereka dapat.</p>
  </header>

  {#if showSummary}
    <section aria-labelledby="summary">
      <h2 id="summary">Daftar pemain</h2>
      <ul>
        {#each players as player}
          <li><span>{player.name.trim()}</span><strong>{player.role}</strong></li>
        {/each}
      </ul>
      <button class="primary" onclick={() => showSummary = false}>Edit susunan pemain</button>
    </section>
  {:else}
    <section aria-labelledby="setup">
      <h2 id="setup">Pengaturan permainan</h2>
      <label for="count">Jumlah pemain</label>
      <input id="count" type="number" min="1" max="50" bind:value={count} onchange={resize} />
      <fieldset>
        <legend>Role yang digunakan</legend>
        <div class="roles">
          {#each roles as role}
            <button aria-pressed={enabledRoles.includes(role)} onclick={() => toggleRole(role)}>{role}</button>
          {/each}
        </div>
      </fieldset>
    </section>

    <section aria-labelledby="players">
      <div class="section-heading">
        <h2 id="players">Pemain dan role</h2>
        <span>{assigned}/{players.length} lengkap</span>
      </div>
      <details>
        <summary>Tempel daftar nama</summary>
        <label for="names">Satu nama per baris</label>
        <textarea id="names" rows="4" bind:value={pastedNames}></textarea>
        <button onclick={importNames}>Terapkan daftar nama</button>
      </details>
      {#if message}<p class="message" role="status">{message}</p>{/if}
      <div class="players">
        {#each players as player, index}
          <div class="player">
            <input aria-label={`Nama pemain ${index + 1}`} placeholder={`Pemain ${index + 1}`} bind:value={player.name} />
            <select aria-label={`Role pemain ${index + 1}`} bind:value={player.role}>
              <option value="">Pilih role</option>
              {#each enabledRoles as role}
                <option value={role}>{role}</option>
              {/each}
            </select>
          </div>
        {/each}
      </div>
      <button class="primary" disabled={assigned !== players.length} onclick={() => showSummary = true}>
        Tinjau susunan pemain
      </button>
    </section>
  {/if}
</main>

<style>
  :global(*) { box-sizing: border-box; }
  :global(body) {
    margin: 0;
    background: #141719;
    color: #f6f2e9;
    font: 1rem/1.5 system-ui, sans-serif;
    color-scheme: dark;
  }
  main { max-width: 480px; margin: auto; padding: 24px 16px 40px; }
  header { padding: 8px 0 20px; }
  p { margin: 4px 0 0; color: #c4c0b6; }
  .eyebrow { color: #f6c676; font-size: .75rem; letter-spacing: .13em; font-weight: 750; }
  h1 { margin: 0; font: 700 clamp(3rem, 13vw, 4.5rem)/1.15 Georgia, serif; }
  h2 { margin: 0 0 12px; font-size: 1.125rem; }
  section { border: 1px solid #373a38; border-radius: 16px; background: #202423; padding: 16px; margin-top: 12px; }
  label, legend { color: #e4ded1; display: block; margin-bottom: 5px; }
  fieldset { padding: 0; margin: 14px 0 0; border: 0; }
  input, select, textarea, button {
    min-height: 44px;
    color: inherit;
    font: inherit;
    background: #181c1b;
    border: 1px solid #65675f;
    border-radius: 8px;
    padding: 8px 10px;
  }
  input, select, textarea { width: 100%; min-width: 0; }
  button { cursor: pointer; }
  button[aria-pressed='true'] { color: #ffdc9b; background: #453821; border-color: #c79b52; }
  :is(input, select, textarea, button, summary):focus-visible { outline: 2px solid #ffd48b; outline-offset: 2px; }
  .roles { display: flex; flex-wrap: wrap; gap: 8px; }
  .section-heading { display: flex; gap: 8px; align-items: baseline; justify-content: space-between; }
  .section-heading span { color: #c4c0b6; font-size: .8125rem; }
  details { margin-bottom: 12px; }
  summary { cursor: pointer; min-height: 44px; padding: 9px 0; color: #f6c676; }
  .players { display: grid; gap: 8px; }
  .player { display: grid; grid-template-columns: minmax(0, 1fr) minmax(112px, 40%); gap: 8px; }
  .primary { width: 100%; margin-top: 16px; background: #f6c676; color: #21190c; font-weight: 700; }
  .primary:disabled { background: #3c3e38; color: #c4c0b6; cursor: default; }
  .message { margin-bottom: 10px; color: #ffd48b; }
  ul { list-style: none; padding: 0; margin: 0; }
  li { display: flex; justify-content: space-between; gap: 12px; padding: 10px 0; border-bottom: 1px solid #434741; }
  li span { overflow-wrap: anywhere; }
  li strong { color: #f6c676; }
</style>
