---
title: "Hemat penggunaan token di AI Agent App | hapus tool context"
date: 2026-09-01T10:00:00+07:00
tags: ["AI", "LLM", "Agent"]
author: "Me"
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: true
description: "Output tool yang numpuk di context window bikin token membengkak dan akurasi LLM ikut turun. Salah satu solusinya: hapus tool context yang udah gak dibutuhkan."
showReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: true
UseHugoToc: true
cover:
    image: "images/ai-agent-token-optimizer/banner.png"
    alt: "Ilustrasi menghapus tool context lama untuk menghemat token"
    caption: "Context editing: hapus output tool lama, hemat token"
    hiddenInSingle: true
editPost:
    URL: "https://github.com/ripabak/ripabak.github.io/content/posts/Ai-Agent-Token-Optimizer.md"
    Text: "Suggest Changes"
    appendFilePath: true
---

Jadi gini, beberapa waktu yang lalu aku nulis tentang [CV-Tailor](/posts/cv-tailor/), dan di post itu aku cerita kalau agent-nya punya tool `get_current_html()` yang bakal dipanggil setiap kali mau ngedit HTML resume. Nah, dari situ aku belajar satu hal yang menurutku penting banget buat siapa aja yang lagi ngembangin **LLM apps**:

> Menjaga context window itu bukan cuma soal biaya token, tapi juga soal kualitas jawaban.

## Kenapa context window yang membengkak itu masalah

Context window yang terlalu besar itu nggak cuma bikin tagihan API membengkak, tapi juga **mempengaruhi hasil LLM itu sendiri**, potensi halusinasinya makin besar. Makin banyak *noise* yang masuk, makin susah model buat fokus ke informasi yang sebenarnya relevan dengan pertanyaan user. *Sounds impossible right?* tapi ini emang salah satu alasan kenapa banyak agent yang jawabannya jadi "aneh" di tengah percakapan panjang.

Itulah kenapa penting banget buat kita bisa **memilih context apa saja yang tetap diteruskan ke model**. Dan pemilihan ini nggak ada patokan universal, sangat bergantung dari *design* AI agent-nya masing-masing.

Contoh kecil aja nih: bayangkan agent kamu dikasih akses ke SQL database. Agent bisa langsung query ke database-nya. Keren sih, tapi output-nya bisa menghasilkan **ribuan baris** hasil query yang bakal memenuhi context window model. Sekali query aja udah gede, apalagi kalau agent-nya nanya berulang-ulang.

## CV Tailor AI

Nah kalau mau contoh yang lebih dekat, coba lihat project yang pernah aku buat ini, [CV-Tailor](/posts/cv-tailor/). Use case-nya gini: Di sistem-nya, agent dikasih akses ke beberapa tool buat ngubah HTML resume user.

Setiap user mau update resume-nya, agent **selalu** manggil tool untuk dapetin konten HTML sekarang (ini diatur di system prompt). Tujuannya supaya proses edit-nya lebih akurat, tool `get_current_html()` menyertakan **nomor baris yang akurat** yang dipakai tool `edit_lines(start, end, new_content)`.

Kenapa harus segitunya? Let say user melakukan beberapa kali adjustment. Bayangin berapa kali `get_current_html()` bakal kepanggil. Setiap edit, nomor barisnya berubah, dan **LLM masih jelek banget kalau disuruh nebak nomor baris**, makanya pendekatan ini dilakukan biar agent selalu punya informasi baris yang fresh.

Nah, di sinilah masalahnya:

> Context window jadi lebih cepat membengkak, bukan karena input output dari AI-nya, tapi karena **output dari tool itu sendiri**.

Satu kali pemanggilan `get_current_html()` bisa nyumbang ribuan token (apalagi kalau resume-nya udah panjang), dan kalau output lama nggak pernah dibersihin, 10x adjustment = 10x output HTML penuh ikut terbawa terus sampai akhir percakapan. *It should be make sense right (?)*

## Solusinya: hapus output tool yang udah nggak kepake

Output dari tool lama sebenarnya udah nggak diperlukan lagi. Untuk kasus CV-Tailor, yang dibutuhin agent cuma versi HTML paling baru. Daripada dibiarkan nyangkut di context window, alangkah baiknya dihapus.

![Context window sebelum & sesudah pruning](images/ai-agent-token-optimizer/context-window.png)

Pendekatan ini di dunia LangChain disebut **context editing**, dan ada middleware bawaan yang siap pakai: `ContextEditingMiddleware` dengan edit strategy `ClearToolUsesEdit`.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ContextEditingMiddleware, ClearToolUsesEdit

agent = create_agent(
    model="gpt-5.5",
    tools=[get_current_html, edit_lines, read_lines],
    middleware=[
        ContextEditingMiddleware(
            edits=[
                ClearToolUsesEdit(
                    trigger=50000,           # pruning jalan kalau token konteks udah lewat 50k
                    keep=3,                  # sisakan output dari 3 tool call terakhir
                    placeholder="[cleared]", # output yang dihapus diganti teks ini
                ),
            ],
        ),
    ],
)
```

Cara kerjanya simpel:

1. Middleware **memonitor jumlah token** di percakapan (`token_count_method` bisa `"approximate"` atau `"model"`).
2. Begitu lewat nilai `trigger`, output dari tool yang paling lama dibersihin, tapi `keep` output terakhir **tetap dipertahankan**.
3. Output yang dibersihin diganti `placeholder` (default-nya `"[cleared]"`), jadi model tetap tahu kalau tool itu pernah dipanggil, tapi nggak perlu baca isi output-nya yang gede.

Ada juga opsi `exclude_tools` kalau ada tool tertentu yang output-nya pengen kamu kunci biar nggak pernah kehapus, dan `clear_tool_inputs=True` kalau mau sekalian bersihin parameter tool call-nya di pesan AI.

### Kalau nggak pakai LangChain

Nggak pakai LangChain? Konsepnya sebenernya gampang, tinggal filter pesan yang ada di *message list* kamu:

```python
from langchain_core.messages import AIMessage, ToolMessage

def prune_old_tool_outputs(messages, keep: int = 3):
    """Hapus output tool lama, sisakan `keep` output terakhir."""
    tool_msgs = [m for m in messages if isinstance(m, ToolMessage)]
    keep_ids = {m.tool_call_id for m in tool_msgs[-keep:]}

    cleaned = []
    for m in messages:
        if isinstance(m, AIMessage):
            # tool_call yang output-nya dihapus ikut dibuang biar konsisten
            m.tool_calls = [tc for tc in m.tool_calls if tc["id"] in keep_ids]
            cleaned.append(m)
        elif isinstance(m, ToolMessage):
            if m.tool_call_id in keep_ids:
                cleaned.append(m)
            # selain itu: skip, udah gak kepake
    return cleaned

messages = prune_old_tool_outputs(messages, keep=3)
```

Catatan kecil: ini versi yang disederhanain banget ya, biar kebayang konsepnya. Di production, mending pakai middleware bawaan LangChain yang udah *battle-tested*, selain itu dia nggak bener-bener "ngebuang" pesannya, tapi ngasih placeholder biar alur tool call-nya tetep konsisten.

## Penutup

Menghapus tool context ini cuma **salah satu** cara ngatur context window. Masih ada metode lain buat nghemat token, misalnya **summarization**, di mana percakapan lama diringkas jadi poin-poin penting biar konteksnya tetep kebawa tapi nggak segede aslinya. Mungkin aku bahas di next write ya :)

Detail lengkap soal middleware bawaan LangChain bisa dibaca di [Context editing di dokumentasi LangChain](https://docs.langchain.com/oss/python/langchain/middleware/built-in#context-editing).

Makasih udah baca, semoga membantu :)