<script>
  import Card from '$lib/components/ui/Card.svelte';
  import Table from '$lib/components/ui/Table.svelte';
  import EmptyState from '$lib/components/ui/EmptyState.svelte';
  import InisialKriteria from '$lib/components/ui/InisialKriteria.svelte';
  import { Trophy, Users, Eye, AlertCircle } from 'lucide-svelte';
  import { getKategoriNilai } from '$lib/spk/moora';
  import { formatAngka } from '$lib/utils/angka';
  import FilterTampilanNama from '$lib/components/ui/FilterTampilanNama.svelte';
  import Input from '$lib/components/ui/Input.svelte';
  import Select from '$lib/components/ui/Select.svelte';
  import { labelKolomNama, nilaiNama, tampilanNamaAktif } from '$lib/stores/tampilanNama';

  export let kriteriaList = [];
  export let bobot = [];
  export let hasil = { baris: [], jumlahLengkap: 0, jumlahAnak: 0 };
  export let ahpSiap = false;
  export let selectedKelasId = null;
  export let waktuPerhitungan = null;
  export let statusSimpanHasil = '';

  /** Kolom identitas anak mengikuti pilihan pada filter tampilan nama. */
  $: jenisTampilan = $tampilanNamaAktif;
  $: labelIdentitas = labelKolomNama(jenisTampilan);

  // Data hasil perhitungan, dijaga tetap aman walau prop belum siap.
  $: daftarBaris = hasil?.baris || [];
  $: jumlahLengkap = hasil?.jumlahLengkap ?? 0;
  $: jumlahAnak = hasil?.jumlahAnak ?? 0;

  // Search & Sort State
  let searchQuery = '';
  let sortBy = 'ranking'; // 'ranking' | 'nama'

  // Reactive filtering and sorting
  $: processedData = daftarBaris
    .filter((baris) => {
      const term = (searchQuery || '').toLowerCase().trim();
      if (!term) return true;
      // Search in nama, nama_panggilan, and kode_anak
      return (baris?.nama || '').toLowerCase().includes(term) ||
             (baris?.nama_panggilan || '').toLowerCase().includes(term) ||
             (baris?.kode_anak || '').toLowerCase().includes(term);
    })
    .sort((a, b) => {
      if (sortBy === 'nama') return (a?.nama || '').localeCompare(b?.nama || '');
      // Sort by ranking (ASC, nulls last)
      const rA = a?.ranking ?? Infinity;
      const rB = b?.ranking ?? Infinity;
      return rA - rB;
    })
    .map((baris, index) => ({
      ...baris,
      no: index + 1
    }));
</script>

<Card className="overflow-hidden p-0">
  <div class="pb-4 md:p-6 border-b border-slate-100 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
    <div class="flex items-center gap-3">
      <div class="w-10 h-10 rounded-xl bg-blue-50 flex items-center justify-center shrink-0">
        <Trophy class="w-5 h-5 text-blue-600" />
      </div>
      <div>
        <h2 class="text-lg font-bold text-slate-900 tracking-tight">Hasil Perhitungan MOORA</h2>
        <p class="text-xs text-slate-500 mt-1 leading-relaxed">
          Nilai Yi dibulatkan 4 angka di belakang koma. Klik baris anak atau tombol Lihat untuk membuka penilaian.
        </p>
      </div>
    </div>
    <div class="flex flex-col items-start lg:items-end gap-2 w-full lg:w-auto">
      <div class="flex items-center gap-2 w-full lg:w-auto">
        <Input 
          type="text" 
          placeholder="Cari anak..." 
          bind:value={searchQuery} 
          className="w-full lg:w-48"
        />
        <Select
          bind:value={sortBy}
          placeholder=""
          options={[
            { value: 'ranking', label: 'Urut: Ranking' },
            { value: 'nama', label: 'Urut: Nama A-Z' }
          ]}
          className="w-40"
        />
      </div>
      <span class="text-xs font-semibold text-slate-500 bg-slate-100 px-3 py-1 rounded-lg whitespace-nowrap">
        Ternilai Lengkap {jumlahLengkap}/{jumlahAnak} Anak
      </span>
      {#if waktuPerhitungan}
        <span class="text-[10px] text-slate-400 font-medium">
          Diperbarui {waktuPerhitungan.toLocaleTimeString('id-ID')}
        </span>
      {/if}
    </div>
  </div>

  <div class="mt-4 md:p-6 space-y-4">
    <!-- Kategori Warna Matriks Keputusan -->
    <div class="flex flex-wrap items-center gap-3 text-xs p-3 bg-slate-50 border border-slate-200 rounded-xl">
      <span class="font-bold text-slate-700">Kategori Skala Nilai:</span>
      <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded text-[10px] font-extrabold bg-emerald-50 text-emerald-700 border border-emerald-200">
        Rendah (1 – 1,6667)
      </span>
      <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded text-[10px] font-extrabold bg-amber-50 text-amber-700 border border-amber-200">
        Sedang (1,6668 – 2,3333)
      </span>
      <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded text-[10px] font-extrabold bg-rose-50 text-rose-700 border border-rose-200">
        Tinggi (2,3334 – 3)
      </span>
    </div>

    <!-- Bobot AHP yang dipakai -->
    <div class="flex flex-wrap sm:columns-2 gap-2">
      {#each kriteriaList as kriteria, index (kriteria.id)}
        <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-[10px] font-bold uppercase tracking-wider bg-slate-100 text-slate-600 border border-slate-200">
          <InisialKriteria inisial={kriteria.inisial} nama={kriteria.nama} />: {formatAngka(bobot[index], 4)}
          <span class="text-slate-400">({kriteria.jenis})</span>
        </span>
      {/each}
    </div>

    {#if daftarBaris.length === 0}
      <EmptyState
        title="Belum ada data untuk dihitung"
        description="Tambahkan anak dan isi jawaban indikator terlebih dahulu."
        icon={Users}
        className="border-dashed bg-slate-50/50"
      />
    {:else}
      <div class="overflow-x-auto">
        <Table
          columns={[
            { key: 'no', label: 'No.', class: 'w-12 sm:w-16' },
            { key: 'identitas', label: labelIdentitas, class: 'w-24 lg:w-40' },
            { key: 'aksi_mobile', label: 'Aksi', class: 'text-center whitespace-nowrap lg:hidden' },
            ...kriteriaList.map(k => ({ key: 'k_' + k.id, label: k.inisial, inisial: k.inisial, nama: k.nama, class: 'text-center' })),
            { key: 'yi', label: 'Nilai Yi', class: 'text-center whitespace-nowrap' },
            { key: 'ranking', label: 'Ranking', class: 'text-center whitespace-nowrap' },
            { key: 'aksi', label: 'Aksi', class: 'text-center whitespace-nowrap hidden lg:table-cell' }
          ]}
          data={processedData.map((baris) => {
            let mapped = {
              ...baris
            };
            (baris?.nilai || []).forEach((val, idx) => {
              if (kriteriaList[idx]) {
                mapped['k_' + kriteriaList[idx].id] = val;
              }
            });
            return mapped;
          })}
          className=""
        >
          <svelte:fragment slot="header" let:col>
            {#if col.key === 'identitas'}
              <FilterTampilanNama variant="header" />
            {:else if col.inisial}
              <InisialKriteria inisial={col.inisial} nama={col.nama} />
            {:else}
              {col.label}
            {/if}
          </svelte:fragment>

          <svelte:fragment slot="cell" let:item let:col>
            {#if col.key === 'identitas'}
              {@const nilai = nilaiNama(item, jenisTampilan)}
              {#if nilai}
                {#if jenisTampilan === 'kode_anak'}
                  <span class="inline-flex items-center px-2.5 py-1 rounded-md text-xs font-bold font-mono bg-slate-100 text-slate-700 border border-slate-200">
                    {nilai}
                  </span>
                {:else}
                  <span class="text-sm font-bold text-slate-800 leading-snug">{nilai}</span>
                {/if}
              {:else}
                <span class="inline-flex items-center px-2 py-0.5 rounded-md text-[10px] font-bold uppercase tracking-wider text-slate-700 border border-slate-300 whitespace-nowrap">
                  Belum diisi
                </span>
              {/if}
            {:else if col.key === 'aksi_mobile'}
              <a
                href={`/penilaian/${item.anak_id}?kelas=${selectedKelasId}`}
                on:click|stopPropagation
                class="inline-flex items-center gap-1.5 px-3 py-2 bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-100 rounded-lg text-[11px] font-bold transition whitespace-nowrap"
              >
                <Eye class="w-3.5 h-3.5" />
                Lihat
              </a>
            {:else if col.key.startsWith('k_')}
              {@const kat = getKategoriNilai(item[col.key])}
              <div class="flex items-center justify-center">
                <span class="inline-block px-2.5 py-1 rounded-lg text-xs font-bold border {kat.bgClass} {kat.textClass} {kat.borderClass}" title="Nilai: {formatAngka(item[col.key], 4)} ({kat.label})">
                  {formatAngka(item[col.key], 4)}
                </span>
              </div>
            {:else if col.key === 'yi'}
              <span class="text-sm font-extrabold text-slate-900 text-center">
                {item.yi !== null ? formatAngka(item.yi, 4) : '—'}
              </span>
            {:else if col.key === 'ranking'}
              {#if item.ranking !== null}
                <span class="inline-flex items-center justify-center min-w-[34px] px-2.5 py-1 bg-blue-600 text-white text-xs font-extrabold rounded-lg">
                  {item.ranking}
                </span>
              {:else if !ahpSiap}
                <span class="text-xs font-bold text-slate-400">—</span>
              {:else}
                <span class="inline-flex items-center px-2.5 py-1 rounded-md text-[10px] font-bold uppercase tracking-wider text-slate-700 border border-slate-300 whitespace-nowrap">
                  Belum lengkap
                </span>
              {/if}
            {:else if col.key === 'aksi'}
              <a
                href={`/penilaian/${item.anak_id}?kelas=${selectedKelasId}`}
                on:click|stopPropagation
                class="inline-flex items-center gap-1.5 px-3 py-2 bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-100 rounded-lg text-[11px] font-bold transition whitespace-nowrap"
              >
                <Eye class="w-3.5 h-3.5" />
                Lihat
              </a>
            {:else}
              {item[col.key] !== undefined && item[col.key] !== null ? item[col.key] : '-'}
            {/if}
          </svelte:fragment>
        </Table>
      </div>

      {#if jumlahLengkap < jumlahAnak}
        <div class="p-3.5 bg-amber-50 border border-amber-100 rounded-xl text-[11px] font-medium text-amber-800 leading-relaxed flex items-start gap-2">
          <AlertCircle class="w-4 h-4 shrink-0 mt-0.5" />
          <div>
            <p>
              {jumlahAnak - jumlahLengkap} anak belum lengkap menjawab seluruh indikator sehingga belum masuk ranking:
            </p>
            <ul class="mt-1.5 space-y-0.5">
              {#each daftarBaris.filter((baris) => !baris.lengkap) as baris (baris.anak_id)}
                <li class="font-semibold">{baris.nama} — {baris.terjawab}/{baris.total} indikator terjawab</li>
              {/each}
            </ul>
          </div>
        </div>
      {/if}
    {/if}
  </div>

  {#if statusSimpanHasil}
    <div class="px-6 py-4 bg-slate-50/50 border-t border-slate-100">
      <p class="text-[11px] text-slate-500 font-medium leading-relaxed">{statusSimpanHasil}</p>
    </div>
  {/if}
</Card>
