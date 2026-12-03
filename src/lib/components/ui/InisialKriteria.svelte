<script>
  export let inisial = '';
  export let nama = '';

  let elemen;
  let tampil = false;
  let posisi = { x: 0, y: 0, diBawah: false };

  function tampilkan() {
    if (!nama || !elemen) return;
    const rect = elemen.getBoundingClientRect();
    const diBawah = rect.top < 48;
    posisi = {
      x: rect.left + rect.width / 2,
      y: diBawah ? rect.bottom + 8 : rect.top - 8,
      diBawah
    };
    tampil = true;
  }

  function sembunyikan() {
    tampil = false;
  }
</script>

<span bind:this={elemen} role="note" on:mouseenter={tampilkan} on:mouseleave={sembunyikan} class="inline-flex">
  <slot>{inisial}</slot>
</span>

{#if tampil}
  <div
    class="pointer-events-none fixed z-[100] -translate-x-1/2 whitespace-nowrap rounded-lg bg-slate-900 px-2.5 py-1.5 text-[10px] font-bold tracking-wide text-white shadow-lg"
    class:-translate-y-full={!posisi.diBawah}
    style={`left: ${posisi.x}px; top: ${posisi.y}px;`}
  >
    {inisial}: {nama}
  </div>
{/if}
