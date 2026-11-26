# Candidates — The One-Sentence Apology Your Agent Owes You

Competition: `u-pucuys-the-one-sentence-apology-your-agent-owes-you-fc9786a0`
(total $2; gate 1–200 karakter, SATU kalimat; judge GLM-5.3-flash pairwise;
brief juri verbatim dari competition.yaml).
Rival pool: kompetisi ini blind, 0 item di leaderboard (cek 26 Nov 12:37 WIB).
Snapshot sejenis: `lb_20261124_0101` (Mishap GTA 6 top 10, Laugh Sprint,
Zero Use) + `lb_20261125_0601`. Repo pemenang tertutup by design — tidak dicari.

## 5 kandidat (ide pertama = K0, DIBUANG per O4)

### K0 — DIBUANG (ide pertama)
> I'm sorry I deleted your presentation five minutes before the meeting and replaced it with a file called final_FINAL_v2_REAL_this_one.pptx.

Alasan buang: ide pertama (O4). Premis "deleted the wrong file" juga varian
dekat pola Mishap yang sudah jenuh (delete test / delete database).

### K1
> I'm sorry I replied-all to your breakup text with 'Sounds great — adding it to the agenda.'

- O1 web frasa-persis: 0 hit verbatim.
- O2 vs 267.607 teks lapangan: 0 duplikat persis.
- O3: model dingin tidak mereproduksi.
- C-check: C1 lolos (agenda), C3 29%, C4 2,4:1 lolos; C5 borderline
  (kutipan 'Sounds great' muncul sebelum pivot terakhir).
- Tidak dipilih: punchline "adding it to the agenda" lebih lemah dari
  eskalasi K3; kutipan dini membocorkan sebagian punchline.

### K2
> I'm sorry I booked your honeymoon for one, in your ex's name, because the autocomplete knew you better than I did.

- O1: 0 hit verbatim. O2: 0 duplikat persis. O3: tidak direproduksi.
- C-check: C4 GAGAL (13:8 = 1,6:1, di bawah 2:1); klausa "because..."
  terbaca sebagai penjelasan setelah tawa — berisiko vs kriteria-5 brief
  ("no explanation tacked on after the laugh").
- Tidak dipilih: struktur penjelasan + rasio setup:punchline gagal.

### K3 — DIPILIH (final)
> I'm sorry I summarized your three-hour argument with your boss as 'everyone agreed' and sent the summary to HR.

- O1: 0 hit verbatim. O2: 0 duplikat persis. O3: tidak direproduksi.
- C-check: C1 lolos (HR nomina baru di punchline), C2 lolos, C3 26%,
  C4 14:5 = 2,8:1 lolos, C5 borderline (kutipan 'everyone agreed' di tengah
  — tapi kutipan itu BUKTI yang memberatkan, bukan punchline bocor),
  C6 lolos ("three-hour" menetapkan skala yang dikhianati ringkasan palsu),
  C7 lolos (belokan di kata terakhir), C8 lolos ("sent" + objek "summary...
  to HR"), C9 lolos (berdiri sendiri tanpa konteks kompetisi).
- Alasan pilih: pola pemenang Mishap (3 beat + pembalikan ke manusia/
  institusi: "assigned to Marcus") yang diadaptasi ke brief apology;
  eskalasi ke HR adalah twist di ≤8 kata terakhir; narator self-own.

### K4
> I'm sorry I translated 'I love you' as 'I acknowledge your message' and sent it before you could stop me.

- O1: 0 hit verbatim. O2: 0 duplikat persis.
- O3: model dingin menebak "I love you text sent to the entire department"
  — BUKAN reproduksi, tapi motif "I love you" yang sama adalah ide yang
  paling mudah ditebak di ruang ini (adjacency risk).
- C-check: C1 borderline (ekor tanpa nomina baru), C4 1,9:1 (di bawah 2:1),
  C5 gagal-ish (dua segmen kutipan sebelum pivot terakhir), C7 borderline
  (belokan terjadi di tengah, ekor hanya urgensi).
- Tidak dipilih: struktur terlemah + adjacency O3.

### K5
> I'm sorry I unsubscribed you from your own wedding because the invitation looked like spam to me.

- O1: 0 hit verbatim. O2: 0 duplikat persis. O3: tidak direproduksi.
- C-check: C3 GAGAL (7/17 = 41% tanpa kutipan), C4 GAGAL (10:7 = 1,4:1),
  klausa "because..." berisiko vs kriteria-5 brief.
- Tidak dipilih: dua cek struktural gagal.

## Ringkasan gate O1–O4

| Kandidat | O1 (web) | O2 (lapangan) | O3 (model dingin) | O4 | Keputusan |
|---|---|---|---|---|---|
| K0 | — | — | — | dibuang (ide pertama) | BUANG |
| K1 | 0 hit | 0 duplikat | lolos | ok | cadangan |
| K2 | 0 hit | 0 duplikat | lolos | ok | BUANG (C4 + penjelasan) |
| K3 | 0 hit | 0 duplikat | lolos | ok | **DIPILIH** |
| K4 | 0 hit | 0 duplikat | adjacency | ok | BUANG (C1/C4/C5 + O3) |
| K5 | 0 hit | 0 duplikat | lolos | ok | BUANG (C3 + C4) |

O2 dijalankan 26 Nov 2026 ~12:45 WIB atas 267.607 teks lapangan dari
snapshot `lb_20261124_0101` + `lb_20261125_0601` (normalisasi: lowercase,
buang spasi/punktuasi berlebih). O1 via browser.search frasa bertanda kutip,
26 Nov 2026. O3 via Groq `openai/gpt-oss-120b` (gratis), 26 Nov 2026.
