# Persiapan Tanya Jawab ICDSOS 2026 — Paper ID 1004

**Paper:** *Household Electricity Consumption Clustering for Targeted Energy Efficiency Policies in Jakarta* (Rafli Hibriansyah Siregar, Fitri Kartiasih)
**Sumber semua angka:** paper rev4 yang diunggah ke OJS (`paper-icdsos-2026/..._rev4_submitted.docx`). Tidak ada angka baru dan tidak ada sitasi baru.

---

## 0. Cara memakai dokumen ini malam ini

1. **Hafalkan bagian 1 (Kartu angka) dan pertanyaan bertanda ★★★.** Sisanya cukup dibaca sekali.
2. **Rumus jawaban: jawab dulu, baru alasan, lalu akui batasnya.** Maksimal 30 detik per jawaban (±60–75 kata). Penonton internasional lebih menghargai jawaban pendek dan jujur.
3. **Kalimat Inggris boleh dibaca seperti naskah.** Penjelasan Indonesia di bawahnya untuk pemahamanmu, tidak diucapkan.
4. **Kalau pertanyaannya di luar paper, jangan menebak angka.** Pakai kalimat penyelamat di bagian 2.
5. **Bu Fitri adalah *corresponding author*.** Kalau pertanyaan menyangkut kebijakan makro atau keputusan editorial, boleh minta beliau menambahkan: *"Perhaps my co-author, Dr. Fitri, would like to add."*

---

## 1. Kartu angka (hafalkan)

| Hal | Angka | Letak di paper |
|---|---|---|
| Sampel | 5,001 households (dari 5,079; 78 dikeluarkan) | 2.2 |
| Golongan daya | 553 di 450 VA · 1,573 di 900 VA · 2,875 di ≥1,300 VA | 2.2 |
| Rata-rata tertimbang konsumsi | 369.61 kWh/month (SE 15.83); median sampel 222.19 | Table 2 |
| Variabel pembentuk | ln kWh · ln non-food expenditure excl. electricity · years of schooling of head | Table 1 |
| Jumlah klaster | K = 2; silhouette 0.3640 (tertinggi); K = 3 → 0.3149 | Table 3 |
| Bootstrap Jaccard | 0.9911 dan 0.9823 (sangat stabil) | Table 4 |
| Pangsa tertimbang | Cluster 1: 60.11% · Cluster 2: 39.89% | Table 7 |
| Konsumsi | 186.61 vs 645.34 kWh/month (≈3.46×); per kapita 60.08 vs 198.88 (≈3.31×) | Table 7 |
| Pangsa listrik di pengeluaran nonmakanan | 7.05% vs 7.63% (hampir sama) | Table 7 |
| AC | 17.02% vs 76.07% (V = 0.553, *post-selection benchmark*) | Table 7–8 |
| Lemari es | 87.27% vs 98.25% (V = 0.214) | Table 7–8 |
| Luas lantai | mean 42.52 vs 106.17 m²; median 30 vs 80 | Table 7 |
| Ukuran RT | 3.65 vs 3.71; design-based p = 0.362 (tidak beda) | Table 7–8 |
| K-Medoids | silhouette 0.3227; pangsa 43.43 / 56.57; ARI 0.4673; 791 RT pindah | Table 4 |
| Sensitivitas | dipotong di kapasitas meteran: 82 RT pindah · 290 RT dikeluarkan: 57 pindah · K-Means tertimbang: 444 pindah, pangsa 69.05 / 30.95 | Table 6 |
| PCA | PC1 65.42% variance; centroid PC1 −0.7887 vs 1.5703; PC2 ≈ 0 | 3.2 |
| Desain sampel | 512 PSU, 6 strata | 2.5 |

**Tiga kalimat inti yang harus keluar kalau ditanya apa pun soal hasil:**
1. *The structure is weak but stable.*
2. *The ordering and the profiling differences are robust; the cluster shares are not.*
3. *Floor area and AC ownership are practical targeting indicators already in Susenas.*

---

## 2. Kalimat penyelamat (hafalkan 4 ini)

| Situasi | Ucapkan |
|---|---|
| Pertanyaan kurang jelas / koneksi putus-putus | *"Sorry, could you please repeat the question? I want to make sure I understand it correctly."* |
| Mau memastikan maksud penanya | *"If I understand correctly, you are asking whether … Is that right?"* |
| Tidak tahu / tidak diuji | *"Thank you, that is a good point. We did not examine that in this study, so I cannot give a figure, but it is a useful direction for further research."* |
| Penanya memberi saran / kritik | *"Thank you for the suggestion. We agree, and we note this as a limitation of the study."* |
| Ingin melempar ke Bu Fitri | *"Perhaps my co-author, Dr. Fitri Kartiasih, would like to add to this."* |

**Jangan:** membantah keras, menyebut angka yang tidak ada di paper, atau berjanji "the result would be the same".

---

## 3. Pertanyaan paling mungkin (★★★)

Lima komentar reviewer OJS adalah petunjuk terbaik tentang apa yang akan ditanyakan ahli. Pertanyaan Q4, Q5, Q6, Q7, dan Q10 berasal langsung dari komentar itu.

### Q1 ★★★ · Why two clusters? Isn't that too coarse for policy?

> "We compared one to eight clusters using the elbow method and the average silhouette coefficient. The largest drop in WCSS is from one to two clusters, and the silhouette is highest at two, 0.3640; at three clusters it falls to 0.3149. K-Medoids also gives its best silhouette at two. Because households are spread along one continuous axis, adding clusters mostly cuts the same axis into more segments. For our recommendation, which is to separate high- and low-consumption households, two groups are sufficient."

**Inti:** dua kriteria setuju; K=3 lebih buruk. Jangan menyebut profil K=3 — tidak pernah dihitung.

### Q2 ★★★ · Your silhouette is only 0.36. Is there really a cluster structure?

> "That is correct, and we state it openly. A value of 0.3640 lies between the 0.2 and 0.5 thresholds of Kaufman and Rousseeuw, so the structure is weak. The principal component plot explains why: households lie along one continuous axis without a gap. So we read the two clusters as a division of a continuous distribution, not as natural groups. What makes the division useful is that it is very stable, with bootstrap Jaccard above 0.98, and that variables not used in clustering, floor area and refrigerator ownership, differ significantly."

**Inti:** lemah diakui → dijelaskan (PCA) → nilai tambah (stabil + penciri independen berbeda).

### Q3 ★★★ · How can it be weak and very stable at the same time?

> "They measure different things. The silhouette measures separation: whether there is a gap between groups. The bootstrap Jaccard measures reproducibility: whether the same split reappears when the sample changes. Our result is a split of a continuous distribution that is cut in almost the same place in every bootstrap sample. Hennig also warns that stable clusters are not necessarily meaningful, which is why we read the two measures together."

**Inti:** *silhouette* = ada celah atau tidak; Jaccard = hasil berulang atau tidak. Analogi: memotong roti tanpa garis potong — potongannya selalu di tempat yang sama, tapi rotinya memang menyambung.

### Q4 ★★★ · You clustered without weights but profiled with weights. Do the clusters represent the sample or the population?

> "Clustering is exploratory: it looks for similarity among the sample households, so it was run unweighted. The membership rule, nearest centroid, applies to any household, and the weights are applied when we report shares and profiles so the figures describe all households in Jakarta. Because this choice affects the boundary, we also ran a survey-weighted K-Means. It moves 444 households, all from Cluster 2 to Cluster 1, and the Cluster 2 share falls from 39.89 to 30.95 percent. But the ordering and the significance of floor area, AC and refrigerator differences remain. So the shares depend on this choice; the profiles do not."

**Inti:** ini komentar reviewer nomor 3. Akui bahwa pangsa bergeser; tekankan arah dan signifikansi bertahan.

### Q5 ★★★ · You used AC ownership to choose the variables and then tested it. Isn't that circular?

> "Yes, and we acknowledge it. AC ownership was one of the criteria for choosing the variable specification, so we do not use it as evidence. It is reported only as a post-selection descriptive benchmark. The hypothesis decision rests on floor area and refrigerator ownership, which are not used at any stage before profiling. Both differ significantly at the 1 percent level in the design-based tests and in the expected direction. Floor area gives the clearer support: a median of 30 versus 80 square metres."

**Inti:** komentar reviewer nomor 2. Jangan membantah sirkularitas.

### Q6 ★★★ · Susenas has no kWh. How reliable is your electricity consumption variable?

> "The kWh field was empty for Jakarta, so we divided monthly electricity expenditure by the tariff of each household's connected-power class: 415 rupiah per kWh for 450 VA, 605 for 900 VA, and 1,444.70 for 1,300 VA and above. This involves simplifications, so the variable should be read as a relative measure of electricity use, not a meter reading. Also, two of the three clustering variables, expenditure and schooling, and all profiling variables do not depend on this conversion."

**Inti:** jujur soal konversi; kWh = ukuran relatif. Tiga penyederhanaan ada di 2.2 (R-2/R-3 dihitung tarif R-1/1.300; tarif prabayar; 900 VA-RTM tidak terpisah).

### Q7 ★★★ · Many 450 VA households exceed the physical meter capacity. How did you handle that?

> "Yes, 226 of 553 households at 450 VA, about 41 percent, and 64 at 900 VA exceed the meter capacity if used at full power all month. Susenas cannot tell us why, so we kept them, and we ran two sensitivity checks: capping consumption at meter capacity moves only 82 households, and excluding the 290 households moves only 57. The structure, shares and profiling differences are almost unchanged."

**Inti:** komentar reviewer nomor 1. Jangan menebak penyebabnya (mis. salah golongan, berbagi meter) sebagai fakta; kalau ditanya, katakan *"possible explanations include misreported power class or shared meters, but Susenas does not allow us to verify this."*

### Q8 ★★★ · How can policymakers actually use these clusters?

> "The main message is that one energy-efficiency programme does not fit all households. For Cluster 2, which uses about 3.5 times more electricity and where three in four households own an AC, programmes should focus on the efficiency of cooling and other high-power appliances, for example SNI standards for AC. For Cluster 1, consumption is already low, so reducing it is not a reasonable target. And because floor area and AC ownership are already recorded in Susenas, they can be used as practical indicators to identify target households without measuring kWh directly."

**Inti:** tiga implikasi di Conclusion. Untuk Klaster 1 **jangan** merekomendasikan pemberian AC (sudah ditarik atas permintaan reviewer dan Bu Fitri).

### Q9 ★★★ · Cluster 1 has low AC ownership in a hot city. Should the government provide cooling?

> "We are careful here. Low AC ownership together with low economic capacity is an indication of an adaptation cooling deficit, as described by Pavanello and colleagues. But we did not measure heat exposure, nor the effect of more AC on total demand, emissions or electricity subsidies. So we report it as a finding about unmet need, not as a basis for recommending cooling provision."

**Inti:** komentar reviewer nomor 4 (*trade-off* emisi). Inilah jebakan paling mungkin dari penonton bidang lingkungan.

### Q10 ★★★ · Why K-Means and not K-Medoids, which is more robust to outliers?

> "We ran K-Medoids on the same distance matrix as a comparison. K-Means had a higher silhouette at every number of clusters, 0.3640 versus 0.3227 at two, and a stronger association with AC ownership. Stability was equally high for both. The outlier problem was already reduced by winsorizing and the log transformation. However, the two memberships are not identical: 791 boundary households move, and the weighted shares reverse to 43 and 57 percent. That is why we say the shares depend on where the method places the boundary, while the profile differences hold."

**Inti:** jujur bahwa pangsa berbalik; tekankan RT yang pindah ada di perbatasan (*silhouette* rata-rata 0.1765).

---

## 4. Pertanyaan menengah (★★)

### Q11 ★★ · What is new compared with previous studies?

> "Previous studies in Jakarta either compared cities, focused on apartment residents, or used utility data, and most socioeconomic studies use regression. Regression tells how consumption changes with each characteristic, but a targeted programme needs discrete groups. Our contribution is a household typology built from official statistics, interpreted with variables not used to form the clusters, and tested with procedures that account for the Susenas sampling design."

### Q12 ★★ · Why only three clustering variables? Why not household size?

> "We kept the variables that directly describe electricity use and socioeconomic level. Household size was excluded because in Jakarta AC energy use, the main driver of household electricity, is explained by floor area and income, while household size relates more to LPG use, following Kubota and colleagues. We also tested specifications with household size and per capita values; adding household size lowered the silhouette to 0.2807. And household size indeed does not differ between clusters in the design-based test, p = 0.362."

### Q13 ★★ · Why non-food expenditure instead of income? Why remove electricity from it?

> "In developing countries, consumption is easier to measure and reflects welfare better than monthly income, which fluctuates more, as Haughton and Khandker note. We removed electricity expenditure so the same information is not counted twice in the distance calculation."

### Q14 ★★ · Which variable drives the clusters most?

> "Non-food expenditure excluding electricity. It has the largest centroid gap and an R-squared of 51.78 percent, and removing it changes membership the most, ARI 0.5496. Electricity consumption still matters: removing it moves about one in ten households."

### Q15 ★★ · Electricity share is about 7 percent in both clusters. What does that mean?

> "The clusters differ in the size of their budget, not in the share they allocate to electricity: 7.05 versus 7.63 percent. Cluster 2 spends about four times more on non-food items, and electricity grows roughly in proportion."

### Q16 ★★ · Why log transformation and winsorizing?

> "Both monetary variables are strongly right-skewed, and K-Means minimizes squared distances, so extreme households would dominate. Winsorizing at the 1st and 99th percentiles limits their influence without dropping households, and the log compresses large values. Without the log, the silhouette rises to 0.6548, but only because it separates a small group of 408 very high spenders; that is an outlier split, not a socioeconomic structure."

### Q17 ★★ · Why not hierarchical clustering, or methods like Gaussian mixture or fuzzy clustering?

> "Hierarchical methods were not used because a dendrogram of 5,001 households cannot be read to set group boundaries, and merges cannot be undone. We agree that, given the weak structure, methods that do not impose sharp boundaries are a good next step; we list this as further research."

**Jangan** mengklaim metode lain "pasti lebih baik" atau "pasti sama".

### Q18 ★★ · If the separation is along one axis, why not simply split at the median of expenditure?

> "The boundary is set by all three variables jointly, with centroid gaps of 1.36, 1.53 and 1.18 standard deviations, and the cut-point comes from the data, not a quantile chosen in advance. A household with high consumption but lower expenditure would be missed by a single-variable split. But I agree that, because the structure is weak, the result is close to cutting one combined index, which is why we read it as a working cut-point for targeting."

**Catatan:** angka 1.36 / 1.53 / 1.18 adalah kolom *Difference* di Table 5 (1.3603, 1.5252, 1.1783).

### Q19 ★★ · Who do the results apply to?

> "To households with a PLN meter in DKI Jakarta in March 2025, at one point in time. The 78 excluded households, without a meter or not using PLN, have lower schooling and lower AC ownership, so the results do not represent them, and the cross-sectional data cannot show change over time."

### Q20 ★★ · Why Kruskal–Wallis and Rao–Scott instead of ANOVA or ordinary chi-square?

> "Floor area is skewed, so we used a rank-based test. And because Susenas uses stratification and clustering in PSUs, the ordinary chi-square no longer follows its reference distribution, so we applied the second-order Rao–Scott correction and a design-based rank test, using the survey package in R. We report both unweighted and design-based versions; the conclusions are the same except for household size."

---

## 5. Pertanyaan jebakan (★) — jangan diangkat sendiri

### Q21 ★ · Was the March 2025 Susenas affected by the 50 percent electricity discount in early 2025?

> "That is a fair point. Susenas does not record whether the reported expenditure was discounted, so our conversion uses normal tariffs. If some reported bills were discounted, converted consumption for households up to 2,200 VA would be understated. The profiling variables and two of the three clustering variables do not depend on this conversion, but we have not quantified the effect."

**Status:** fakta diskon 50% (Jan–Feb 2025) dan waktu pencacahan **[PERLU VERIFIKASI]**, tidak ada di paper. Hanya dipakai bila ditanya; jangan sebut tanggal atau nomor Kepmen.

### Q22 ★ · Did you check other indices, such as Calinski–Harabasz or the gap statistic?

> "We used two complementary criteria, the elbow and the silhouette, which agree. No single index is always correct across datasets, as Hassan and colleagues show. The Calinski–Harabasz index can be computed from the WCSS values in table 3, and it is also highest at two clusters."

**Status:** nilai CH dihitung dari Table 3 (K=2: 3,516.0; K=3: 3,199.2; turun terus sampai K=8: 2,403.1) — **tidak ada di paper dan belum dijalankan di R**. Sebut arah saja ("also highest at two"), jangan sebut angkanya kecuali didesak.

### Q23 ★ · Why use the 1,300 VA tariff for R-2 and R-3 households who pay more?

> "Susenas only records the connected-power class up to 1,300 VA or more, so we cannot identify R-2 or R-3 customers. Using the lower tariff overstates their converted consumption, which we state in the method section. Since these households are already in the high-consumption group, the effect is mainly on the level of kWh, not on the ordering."

**Status:** kalimat terakhir adalah **[PENALARAN]**, belum diuji. Boleh dihilangkan bila ragu.

### Q24 ★★ · Is this from your thesis? What changed after the review?

> "Yes, this paper is based on my diploma thesis at Politeknik Statistika STIS, supervised by Dr. Fitri Kartiasih. The data and main results are the same. After the review, we added sensitivity checks, treated AC ownership as a descriptive benchmark rather than evidence, and withdrew the cooling recommendation for the low-consumption cluster."

**Rincian:** lihat `Perubahan_TA_ke_Paper_ICDSOS.md`.

---

## 6. Hal yang **tidak boleh** diucapkan

| Jangan | Kenapa |
|---|---|
| "The clusters are natural groups" | *Silhouette* 0.3640 = struktur lemah |
| "39.89 percent of households are high consumers" tanpa keterangan | Pangsa adalah besaran paling tidak stabil (39.89 / 56.57 / 30.95 tergantung metode) |
| "AC ownership proves our hypothesis" | AC = *post-selection descriptive benchmark* |
| "The government should provide AC to Cluster 1" | Rekomendasi sudah ditarik |
| "Connected power differs, which confirms the clusters" | Kaitannya sebagian mekanis (tarif konversi) |
| Profil tiga klaster, angka CH, angka diskon | Tidak pernah dihitung / tidak ada di paper |

---

## 7. Sitasi

Tidak ada sitasi baru. Semua nama yang disebut dalam jawaban sudah ada di daftar pustaka paper: Kaufman & Rousseeuw [31], Everitt et al. [26], Hennig [34], Pavanello et al. [15], Kubota et al. [9], Haughton & Khandker [21], Hassan et al. [29], Rao & Scott [38], Lumley [39]. Status mengikuti paper yang sudah diterima.

| Klaim di dokumen ini | Status |
|---|---|
| Seluruh angka bagian 1 dan Q1–Q20 | Dari paper rev4 |
| Diskon 50% Jan–Feb 2025 (Q21) | [PERLU VERIFIKASI] |
| Nilai Calinski–Harabasz (Q22) | Dihitung dari Table 3, belum dijalankan di R |
| Arah bias R-2/R-3 terhadap urutan klaster (Q23) | [PENALARAN] |
