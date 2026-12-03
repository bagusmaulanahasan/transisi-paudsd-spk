Langkah perhitungannya:

1. Menyusun matriks keputusan X dengan m alternatif dan n kriteria
   Rumus: X = [xᵢⱼ], i = 1, 2, …, m; j = 1, 2, …, n
   Keterangan:
   X = matriks keputusan
   xᵢⱼ = nilai alternatif ke-i pada kriteria ke-j
   m = jumlah alternatif
   n = jumlah kriteria

2. Menormalisasi dengan pembagi akar jumlah kuadrat tiap kriteria
   Rumus: x*ᵢⱼ = xᵢⱼ / √( Σᵢ₌₁ᵐ xᵢⱼ2)
   x*ᵢⱼ = nilai ternormalisasi alternatif ke-i pada kriteria ke-j
   xᵢⱼ = nilai alternatif ke-i pada kriteria ke-j
   Σᵢ₌₁ᵐ xᵢⱼ2 = jumlah kuadrat seluruh nilai pada kriteria ke-j
   √( Σᵢ₌₁ᵐ xᵢⱼ2 ) = pembagi kriteria ke-j

3. Menghitung nilai normalisasi terbobot dengan bobot wⱼ dari AHP
   Rumus: yᵢⱼ = wⱼ · x*ᵢⱼ
   Keterangan:
   yᵢⱼ = nilai normalisasi terbobot alternatif ke-i pada kriteria ke-j
   wⱼ = bobot kriteria ke-j hasil AHP
   x*ᵢⱼ = nilai ternormalisasi

4. Menghitung nilai optimasi, yaitu jumlah nilai kriteria benefit dikurangi jumlah nilai kriteria cost
   Rumus: yᵢ = Σⱼ₌₁ᵍ yᵢⱼ − Σⱼ₌g₊₁ⁿ yᵢⱼ
   Keterangan:
   yᵢ = nilai optimasi alternatif ke-i
   g = jumlah kriteria benefit
   (n − g) = jumlah kriteria cost
   yij = nilai normalisasi terbobot
   Kriteria benefit diurutkan lebih dahulu (j = 1 sampai g), kemudian kriteria cost (j = g+1 sampai n).
   Jika seluruh kriteria berjenis benefit, rumusnya menjadi: yᵢ = Σⱼ₌₁ⁿ wⱼ · x*ᵢⱼ
   Keterangan:
   yᵢ = nilai optimasi alternatif ke-i
   n = jumlah kriteria
   j = indeks kriteria, dari 1 sampai n
   wj = bobot kriteria ke-j hasil AHP
   x*ᵢⱼ = nilai ternormalisasi alternatif ke-i pada kriteria ke-j
   wⱼ · x\*ᵢⱼ = nilai normalisasi terbobot (yᵢⱼ) pada langkah 3

5. Mengurutkan alternatif dari yᵢ terbesar ke terkecil. Alternatif dengan yᵢ terbesar menempati peringkat pertama.
