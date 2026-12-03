1. Menyusun matriks perbandingan berpasangan A berukuran n × n
   Rumus: A = [aᵢⱼ], dengan aᵢᵢ = 1 dan aⱼᵢ = 1 / aᵢⱼ
   Keterangan:
   A = matriks perbandingan berpasangan
   n = Jumlah Kriteria
   aᵢⱼ = tingkat kepentingan kriteria ke-i terhadap kriteria ke-j
   aᵢᵢ = elemen diagonal, bernilai 1 karena kriteria dibandingkan dengan dirinya sendiri
   aⱼᵢ = kebalikan dari aᵢⱼ
   Setelah matriks terisi, nilai pada setiap kolom dijumlahkan. Dengan rumus:
   Sj = Σₖ₌₁ⁿ aₖⱼ
   Keterangan:
   Sj = Jumlah seluruh elemen pada kolom ke-j matriks perbandingan
   aₖⱼ = elemen matriks perbandingan pada baris ke-k dan kolom ke-j
   k = indeks baris yang dijumlahkan, dari 1 sampai n

2. Menormalisasi matriks dengan membagi setiap elemen dengan jumlah kolomnya
   Rumus: a’ᵢⱼ = aᵢⱼ / Sj
   Keterangan:
   a’ᵢⱼ = elemen matriks ternormalisasi pada baris ke-i dan kolom ke-j
   aᵢⱼ = elemen matriks perbandingan pada baris ke-i dan kolom ke-j
   Sj = jumlah kolom ke-j (langkah 1)

3. Menghitung bobot prioritas sebagai rata-rata baris matriks ternormalisasi
   Rumus: wᵢ = (1/n) Σⱼ₌₁ⁿ a’ᵢⱼ, dengan Σᵢ wᵢ = 1
   Keterangan:
   wᵢ = bobot prioritas kriteria ke-i
   n = jumlah kriteria
   a’ᵢⱼ = elemen matriks ternormalisasi
   Σᵢ wᵢ = 1 = jumlah seluruh bobot harus sama dengan 1

4. Menghitung vektor jumlah terbobot (perkalian matriks A dengan vektor bobot w)
   Rumus: (Aw)ᵢ = Σⱼ₌₁ⁿ aᵢⱼ wⱼ
   Keterangan:
   (Aw)ᵢ = elemen ke-i dari vektor jumlah terbobot
   aᵢⱼ = elemen matriks perbandingan pada baris ke-i dan kolom ke-j
   wj = bobot prioritas kriteria ke-j

5. Menghitung nilai eigen maksimum
   Rumus: λmaks = (1/n) Σᵢ₌₁ⁿ (Aw)ᵢ / wᵢ
   Keterangan:
   λmaks = nilai eigen maksimum
   n = jumlah kriteria
   (Aw)ᵢ = elemen ke-i vektor jumlah terbobot
   wi = bobot prioritas kriteria ke-i

6. Menghitung Consistency Index (CI)
   Rumus: CI = (λmaks − n) / (n − 1)
   Keterangan:
   CI = Consistency Index, ukuran penyimpangan matriks dari konsistensi sempurna
   λmaks = nilai eigen maksimum
   n = jumlah kriteria

7. Menghitung Consistency Ratio (CR)
   Rumus: CR = CI / RI
   Keterangan:
   CR = Consistency Ratio, rasio konsistensi
   CI = Consistency Index
   RI = Random Index
