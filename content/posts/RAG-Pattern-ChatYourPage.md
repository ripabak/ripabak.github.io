---
title: "Memilih RAG Pattern di ChatYourPage"
date: 2026-08-25T12:00:00+07:00
tags: ["Projects", "AI", "LLM", "Agent", "RAG"]
author: "Me"
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: true
description: "Cerita implementasi RAG di ChatYourPage — dihadapkan pada dua pilihan arsitektur: 2-Step RAG yang simple & predictable vs Agentic RAG yang fleksibel, plus alasan kenapa akhirnya memilih salah satunya."
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: true
UseHugoToc: true
editPost:
    URL: "https://github.com/ripabak/ripabak.github.io/content/posts/RAG-Pattern-ChatYourPage.md"
    Text: "Suggest Changes"
    appendFilePath: true
---

Beberapa waktu yang lalu aku nulis tentang [ChatYourPage](/posts/chatyourpage/), dan di post itu aku sempat *mention* kalau agent-nya pakai `RAG` (*Retrieval Augmented Generation*) sebagai salah satu tool-nya. Nah, sekarang aku mau cerita lebih dalam — soal bagian yang sebenernya paling seru (dan lumayan pusing) waktu implementasinya: **memilih RAG pattern mana yang mau dipakai**.

## Kenapa sih RAG?

Sebenernya simple aja konsepnya. LLM itu punya dua keterbatasan besar:

1. **Context window terbatas** — gak mungkin masukin seluruh dokumen ke model secara langsung, apalagi kalau datanya udah gede.
2. **Knowledge-nya statis** — LLM cuma tahu informasi dari data training-nya, jadi informasi terbaru gak akan dia tahu kecuali memang dikasih tau.

Nah `RAG` ini jawabannya... instead of giving semua dokumen ke LLM secara langsung (yang di mana gak selalu *works* kalau data besar), kita cari dulu bagian mana yang relevan dengan pertanyaan user, baru bagian itu aja yang dikasih ke LLM sebagai konteks. Hasilnya jauh lebih hemat token, lebih relevan, dan — bonusnya — kalau dokumennya terus di-update, informasi terbaru pun bisa didapat. *It should be make sense right (?)*

## Gimana proses RAG bekerja

![RAG Flow](images/rag-pattern-chatyourpage/rag-flow.png)

Kurang lebih ada 2 fase:

**1. Indexing** — dokumen (PDF, URL, atau teks) dipecah jadi *chunks*, diubah jadi *vector* pakai *embedding model*, terus disimpan di *vector store*.

**2. Retrieval & Generation** — pas user nanya, pertanyaannya di-*embedding* juga, dicari kemiripannya di vector store, diambil *top-k chunks* yang paling relevan, terus dikasih ke LLM sebagai konteks buat generate jawaban.

Simpel kan? nah di sini mulai muncul masalah design-nya.

## Dua RAG pattern yang aku hadapi

Waktu implementasi di ChatYourPage, aku dihadapkan sama 2 pattern RAG architecture yang bisa aku pakai:

| Pattern | Description | Control | Flexibility | Latency | Use Case |
|---|---|---|---|---|---|
| **2-Step RAG** | Retrieval selalu terjadi sebelum generation. Simple & predictable | ✅ High | ❌ Low | ⚡ Fast | FAQ, documentation bots |
| **Agentic RAG** | Agent (LLM) memutuskan kapan & bagaimana retrieve saat reasoning | ❌ Low | ✅ High | ⏳ Variable | Research assistant dengan banyak tools |
| **Hybrid RAG** | Kombinasi keduanya dengan validation steps | ⚖️ Medium | ⚖️ Medium | ⏳ Variable | Domain-specific Q&A dengan quality validation |

### 1. 2-Step RAG

![2-Step RAG](images/rag-pattern-chatyourpage/rag-2step.png)

Pattern paling simpel: *retrieval always happens before generation*. Alurnya pasti dan predictable — pertanyaan masuk → retrieve dokumen → generate jawaban. Gak ada negosiasi, langsung jalan.

Plus:
- **Simple & predictable** — gampang di-debug, perilakunya konsisten.
- **Latency cepet & stabil** — jumlah LLM call-nya udah ketauan dari awal.
- Cocok buat use case yang kebutuhannya jelas, kayak FAQ bot atau documentation bot.

Minus:
- **Kaku** — retrieve selalu jalan, walaupun pertanyaannya sebenernya gak butuh.
- Kontrol ada di pipeline, bukan di model — susah adaptasi kalau pertanyaannya di luar dugaan.

### 2. Agentic RAG

![Agentic RAG](images/rag-pattern-chatyourpage/rag-agentic.png)

Pattern kedua: *an LLM-powered agent decides when and how to retrieve during reasoning*. Jadi bukan pipeline yang nentuin, tapi **agent-nya sendiri yang mikir** — kapan perlu cari info eksternal, tool mana yang mau dipakai, dan kapan berhenti searching.

Plus:
- **Flexible** — agent bisa decide apakah pertanyaan butuh retrieval atau gak.
- Bisa pakai banyak tool sekaligus (retriever, fetch halaman, dsb.) dan milih sendiri yang paling cocok.
- Lebih natural buat interaksi yang gak bisa ditebak.

Minus:
- **Kurang predictable** — latency-nya variable, tergantung agent mau retrieve berapa kali.
- Konsumsi token bisa lebih tinggi karena ada proses *reasoning*.
- Lebih susah di-debug.

Sebenernya ada satu lagi, **Hybrid RAG** — kombinasi keduanya dengan *validation steps* (query enhancement, retrieval validation, answer validation).

![Hybrid RAG](images/rag-pattern-chatyourpage/rag-hybrid.png)

Tapi itu terlalu *advanced* menurutku dan kurang cocok kalau diterapkan di ChatYourPage — bayangin aja tiap pertanyaan harus lewat validasi berlapis-lapis, sedangkan chatbot-nya harusnya responsif... nah skip aja deh wkwk.

## Keputusan akhir

At the end, untuk [ChatYourPage](https://chatyourpage.com/) aku memilih **Agentic RAG**, karena:

1. **ChatYourPage itu agent, bukan cuma RAG pipeline.** Dia punya beberapa tool — retriever RAG, *fetch* halaman website, dan tahu isi halaman yang lagi dibuka user. Kalau pakai 2-Step RAG yang kaku, tool-tool lain itu jadi gak kepake maksimal. Agent-nya harus bisa *decide* secara internal kapan harus search, kapan harus fetch halaman, dan kapan cukup jawab sendiri.

2. **Gak semua pertanyaan butuh retrieval.** Pertanyaan kayak "kamu siapa?" atau "bisa apa aja?" gak perlu nyari di vector store — kalau dipaksa retrieve terus, malah boros token dan kadang konteksnya jadi kurang relevan. Dengan Agentic RAG, agent bisa langsung jawab tanpa retrieve kalau emang gak perlu. *It just makes sense*.

3. **Butuh fleksibilitas tool.** User bisa nanya soal isi halaman yang lagi dia lihat, atau nanya soal FAQ yang ada di halaman terpisah. Agent harus bisa milih tool mana yang paling pas — bukan cuma search di dokumen, tapi juga bisa *fetch* halaman tertentu. Ini yang cuma bisa jalan kalau agent-nya yang pegang kendali.

Memang ada trade-off-nya — kontrol dan latency yang lebih rendah — tapi buat use case chatbot yang harus adaptif, aku lebih milih jawaban yang relevan di atas segalanya.

Satu catatan menarik: di dalam agentic RAG, tool *retriever*-nya sendiri tetap jalan dengan cara 2-Step (retrieve dulu, baru generate). Jadi sebenernya mereka nggak saling lawan, malah saling melengkapi — *agentic* yang ngatur kapan, *2-step* yang ngerjain.

Referensi lengkap soal pattern ini bisa dibaca di [LangChain docs](https://docs.langchain.com/oss/python/deepagents/retrieval#building-a-knowledge-base).

Kalau kamu penasaran cara kerja ChatYourPage secara langsung, bisa cobain di [chatyourpage.com](https://chatyourpage.com/) — masih BETA dan free kok. Makasih udah baca, semoga membantu :)