<script lang="ts">
  import { onMount } from 'svelte';

  const roleRules = {
    Villager: 'Berdiskusi dan ikut voting pada siang hari.',
    Wolf: 'Memilih penduduk untuk dimangsa setiap malam.',
    Seer: 'Memeriksa apakah satu pemain adalah Wolf setiap malam.',
    Guardian: 'Melindungi satu pemain dari serangan Werewolf setiap malam.',
    Hunter: 'Boleh menembak pemain mana pun pada malam hari. Jika menembak, Hunter wajib melewatkan malam berikutnya dan boleh menembak lagi pada malam setelahnya.',
    Witch: 'Memiliki eliksir untuk melindungi pemain dan racun untuk mengeliminasi pemain.',
    'Wolf Seer': 'Mencari Seer setiap malam.',
    'Alpha Wolf': 'Tidak terdeteksi sebagai Wolf saat diperiksa Seer.',
    'Omega Wolf': 'Tereliminasi jika Alpha Wolf tereliminasi lewat voting.',
    'Lone Wolf': 'Bangun sendiri pada malam hari, terpisah dari Wolf lain.',
    'Wolf Cub': 'Jika Wolf Cub mati, kelompok Wolf memangsa dua penduduk pada fase malam berikutnya.',
    Sorcerer: 'Memilih satu pemain. Jika Sorcerer mati, pemain pilihan itu menjadi Wolf.',
    Detective: 'Boleh memeriksa identitas pemain yang sudah mati hingga tiga kali sepanjang permainan.',
    'Wise Man': 'Bisa menggagalkan hasil voting pada siang hari.',
    Poison: 'Jika dimangsa oleh Wolf, Wolf yang memangsanya ikut tereliminasi.',
    Twins: 'Kedua pemain yang memegang kartu Twins saling mengenal.',
    Joker: 'Jika tereliminasi lewat voting, Joker menang dan permainan berakhir.',
    Testator: 'Memilih satu pemain. Jika pemain pilihan itu mati, Testator mewarisi role pemain tersebut.',
    Impersonator: 'Meniru seorang penduduk dan mengambil role penduduk tersebut.',
    Lycan: 'Penduduk yang terlihat sebagai Wolf saat diperiksa Seer.',
    Switcher: 'Menukar kartunya sendiri dengan kartu pemain lain.',
    Traitor: 'Penduduk yang berubah menjadi Wolf ketika semua Wolf mati.',
    King: 'Dilindungi oleh Soldier saat diserang Wolf atau tereliminasi lewat voting.',
    Soldier: 'Mengorbankan diri jika King mati.',
    'Apprentice Seer': 'Apprentice Seer dan Seer saling mengenal. Jika Seer mati, Apprentice Seer menjadi Seer.'
  };
  type Role = keyof typeof roleRules;
  // The card artwork follows this order in a 5 × 5 sprite sheet.
  const roles = Object.keys(roleRules) as Role[];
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

  function normalizeRole(role: string): Role | '' {
    if (role === 'Doctor') return 'Guardian';
    if (role === 'Werewolf') return 'Wolf';
    return roles.find((item) => item === role) ?? '';
  }

  onMount(() => {
    try {
      const saved = localStorage.getItem(draftKey);
      if (saved) {
        const draft = JSON.parse(saved);
        players = draft.players.map((player: Player) => ({
          ...player,
          role: normalizeRole(player.role)
        }));
        const savedRoles: string[] = draft.enabledRoles;
        enabledRoles = [...new Set(savedRoles.map(normalizeRole).filter((role) => role !== ''))];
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

  function toggleRole(role: Role) {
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
    <p class="eyebrow">Panel moderator</p>
    <h1>Werewolf</h1>
    <p>Siapkan pemain dan catat role sesuai kartu yang mereka dapat.</p>
    {#if !showSummary}
      <nav aria-label="Bagian panel">
        <a href="#setup">Pilih role</a>
        <a href="#players">Isi pemain</a>
      </nav>
    {/if}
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
    <div class="workspace">
      <section aria-labelledby="setup">
        <h2 id="setup">Pengaturan permainan</h2>
        <label for="count">Jumlah pemain</label>
        <input id="count" type="number" min="1" max="50" bind:value={count} onchange={resize} />
        <fieldset>
          <legend>Role yang digunakan</legend>
          <div class="roles">
            {#each roles as role, index (role)}
              <button class="role-card" aria-pressed={enabledRoles.includes(role)} onclick={() => toggleRole(role)}>
                <span class="role-name">{role}</span>
                <span
                  class="role-art"
                  aria-hidden="true"
                  style:background-position={`${(index % 5) * 25}% ${Math.floor(index / 5) * 25}%`}
                ></span>
                <span class="role-state" aria-hidden="true">{enabledRoles.includes(role) ? '✓' : '+'}</span>
              </button>
            {/each}
          </div>
          {#if enabledRoles.length}
            <details>
              <summary>Aturan role aktif</summary>
              <dl>
                {#each enabledRoles as role}
                  <dt>{role}</dt>
                  <dd>{roleRules[role]}</dd>
                {/each}
              </dl>
            </details>
          {/if}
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
    </div>
  {/if}
</main>

<style>
  @font-face {
    font-family: 'Barlow Condensed';
    src: url('/fonts/barlow-condensed-latin-700-normal.woff2') format('woff2');
    font-weight: 700;
    font-display: swap;
  }
  @font-face {
    font-family: 'DM Sans';
    src: url('/fonts/dm-sans-latin-400-normal.woff2') format('woff2');
    font-display: swap;
  }

  :global(*) { box-sizing: border-box; }
  :global(body) {
    --ink: #191511;
    --paper: #f3e7d3;
    --muted: #bcab99;
    --edge: #4a3c33;
    --red: #a8382c;
    --display: 'Barlow Condensed', 'Arial Narrow', sans-serif;
    margin: 0;
    background: #110e0e;
    color: var(--paper);
    font: 1rem/1.5 'DM Sans', system-ui, sans-serif;
    color-scheme: dark;
  }

  main { width: min(100% - 32px, 1120px); margin: auto; padding: 28px 0 48px; }
  header {
    display: grid;
    align-content: center;
    min-height: 280px;
    padding: clamp(22px, 6vw, 68px);
    border: 1px solid var(--edge);
    background:
      linear-gradient(90deg, #150e0efc 0%, #150e0ee8 28%, #150e0e14 80%),
      #211615 url('/werewolf-hero.webp') center 49% / cover no-repeat;
  }
  header p { max-width: 28ch; margin: 12px 0 0; }
  .eyebrow {
    margin: 0;
    color: #f3ae93;
    font: 700 1.05rem/1 var(--display);
    letter-spacing: .18em;
    text-transform: uppercase;
  }
  h1, h2, legend { font-family: var(--display); font-weight: 700; }
  h1 { margin: 0; font-size: clamp(3.25rem, 10vw, 7.5rem); line-height: .95; text-transform: uppercase; }
  h2 { margin: 0 0 14px; font-size: clamp(1.75rem, 3vw, 2.25rem); line-height: 1; }
  nav { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 18px; }
  nav a {
    display: inline-flex;
    align-items: center;
    min-height: 44px;
    padding: 8px 14px;
    border: 1px solid #ad806a;
    border-radius: 4px;
    background: #261a17;
    color: var(--paper);
    text-decoration: none;
  }
  nav a:hover { background: #4b2924; }
  .workspace { display: grid; grid-template-columns: minmax(0, 1.5fr) minmax(0, 1fr); align-items: start; gap: 16px; }
  section { border: 1px solid var(--edge); background: #1c1615; padding: clamp(14px, 2.4vw, 24px); margin-top: 16px; }
  label, legend { display: block; margin-bottom: 6px; }
  label { color: var(--muted); }
  legend { padding: 0; font-size: 1.25rem; }
  fieldset { min-width: 0; padding: 0; margin: 20px 0 0; border: 0; }
  input, select, textarea, button {
    min-height: 44px;
    color: inherit;
    font: inherit;
    background: #120f0e;
    border: 1px solid #665247;
    border-radius: 4px;
    padding: 8px 10px;
  }
  input, select, textarea { width: 100%; min-width: 0; }
  input[type='number'] { width: min(100%, 9rem); }
  button { cursor: pointer; }
  :is(a, input, select, textarea, button, summary):focus-visible { outline: 2px solid #ffc9a7; outline-offset: 3px; }
  .roles { display: grid; grid-template-columns: repeat(5, minmax(0, 1fr)); gap: 9px; }
  .role-card {
    position: relative;
    display: grid;
    grid-template-rows: minmax(2.5rem, auto) 1fr;
    overflow: hidden;
    padding: 0;
    border: 2px solid #746052;
    background: #f1e4cf;
    color: var(--paper);
    transition: transform 180ms ease, border-color 180ms ease, box-shadow 180ms ease;
  }
  .role-name {
    z-index: 1;
    display: grid;
    place-items: center;
    padding: 4px;
    background: #291f1c;
    font: 700 clamp(.83rem, 1.5vw, 1rem)/1 var(--display);
    text-transform: uppercase;
    transition: background-color 180ms ease;
  }
  .role-art {
    display: block;
    width: 100%;
    aspect-ratio: 1;
    background: url('/role-cards.webp') no-repeat;
    background-size: 500% 500%;
    transition: transform 220ms ease;
  }
  .role-state {
    position: absolute;
    right: 4px;
    bottom: 4px;
    display: grid;
    place-items: center;
    width: 19px;
    height: 19px;
    border-radius: 50%;
    background: #291f1c;
    font-size: .75rem;
  }
  .role-card[aria-pressed='true'] { border-color: #f19675; box-shadow: 0 0 0 1px #f19675; }
  .role-card[aria-pressed='true'] :is(.role-name, .role-state) { background: #9a3025; }
  @media (hover: hover) {
    .role-card:hover { transform: translateY(-3px); }
    .role-card:hover .role-art { transform: scale(1.08); }
  }
  .role-card:active { transform: scale(.95); }
  .section-heading { display: flex; flex-wrap: wrap; gap: 4px 10px; align-items: baseline; justify-content: space-between; }
  .section-heading span { color: var(--muted); font-size: .875rem; }
  details { margin: 4px 0 12px; }
  fieldset details { margin: 10px 0 0; }
  summary { cursor: pointer; min-height: 44px; padding: 10px 0; color: #f3ae93; }
  dl { margin: 0; }
  dt { font-weight: 700; }
  dd { margin: 0 0 10px; color: var(--muted); }
  .players { display: grid; gap: 8px; }
  .player { display: grid; grid-template-columns: minmax(0, 1fr) minmax(108px, 45%); gap: 8px; }
  .primary { width: 100%; margin-top: 16px; background: var(--red); color: #fff6ed; font-weight: 700; }
  .primary:disabled { background: #362b27; color: #c5b09f; cursor: default; }
  .message { margin-bottom: 10px; color: #ffc9a7; }
  ul { list-style: none; padding: 0; margin: 0; }
  li { display: flex; justify-content: space-between; gap: 12px; padding: 10px 0; border-bottom: 1px solid var(--edge); }
  li span { overflow-wrap: anywhere; }
  li strong { color: #f3ae93; }

  @media (max-width: 740px) {
    main { padding-top: 16px; }
    .workspace { grid-template-columns: minmax(0, 1fr); gap: 0; }
    header {
      min-height: 225px;
      background-position: center, 74% center;
      background-image: linear-gradient(90deg, #150e0efc, #150e0ed9 45%, #150e0e42), url('/werewolf-hero.webp');
    }
  }
  @media (max-width: 480px) {
    .roles { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  }
  @media (prefers-reduced-motion: reduce) {
    .role-card, .role-name, .role-art { transition: none; }
    .role-card:is(:hover, :active), .role-card:hover .role-art { transform: none; }
  }
</style>
