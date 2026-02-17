# Planning Website SaaS: AI Landing Page Generator

Sistem SaaS ini dirancang untuk menghasilkan landing page dengan konversi tinggi berdasarkan input bisnis minimal (Niche, Target Market, dan USP).

## 1. Arsitektur Sistem

Arsitektur ini menggunakan pendekatan **Modern Web Stack** yang mengutamakan kecepatan, skalabilitas, dan kemudahan integrasi AI.

### Komponen Utama:
1.  **Client-Side (Next.js App Router)**:
    *   Interface untuk input data (Form: Niche, Audience, USP).
    *   Live Preview editor untuk melihat landing page yang dihasilkan.
    *   Dashboard manajemen proyek.
2.  **Server-Side (Next.js Server Actions & API Routes)**:
    *   Logika bisnis untuk pemrosesan data.
    *   Integrasi dengan LLM (OpenAI/Anthropic).
    *   Manajemen autentikasi dan otorisasi.
3.  **AI Orchestrator**:
    *   Modul khusus untuk menyusun prompt (Prompt Engineering).
    *   Parser untuk mengubah output teks AI menjadi struktur data JSON yang kompatibel dengan template.
4.  **Database (PostgreSQL via Supabase)**:
    *   Menyimpan konfigurasi landing page, data pengguna, dan statistik performa (jika ada).
5.  **Storage**:
    *   Penyimpanan aset gambar (logo, hero image) yang diunggah pengguna atau dihasilkan AI (DALL-E/Midjourney).

---

## 2. Tech Stack

| Layer | Technology | Alasan |
| :--- | :--- | :--- |
| **Framework** | Next.js (React) | SEO friendly, Server-Side Rendering, API Routes terintegrasi. |
| **Styling** | Tailwind CSS | Utility-first, sangat cepat untuk prototyping template modular. |
| **UI Components** | Shadcn UI | Komponen yang mudah dikustomisasi dan aksesibel. |
| **AI Engine** | OpenAI GPT-4o / Claude 3.5 Sonnet | Model bahasa tercanggih untuk copywriting persuasif. |
| **Database/Auth** | Supabase | Solusi Backend-as-a-Service yang cepat dengan Postgres dan Auth bawaan. |
| **ORM** | Prisma | Type-safe database access untuk TypeScript. |
| **Payments** | Stripe | Standar industri untuk penagihan SaaS (Subscription). |
| **Deployment** | Vercel | Optimasi performa Next.js terbaik. |

---

## 3. AI Prompt Strategy

Strategi prompt dibagi menjadi beberapa tahap untuk memastikan output yang konsisten dan berkualitas tinggi (berbasis framework marketing seperti AIDA atau PAS).

### Struktur Prompt:
1.  **Context Injection**: Memberikan peran kepada AI sebagai "Expert Conversion Copywriter & Conversion Rate Optimizer".
2.  **Input Data**: Menyertakan `Niche`, `Target Market`, dan `USP` ke dalam prompt.
3.  **Framework Guidance**: Menginstruksikan AI untuk mengikuti struktur AIDA (Attention, Interest, Desire, Action).
4.  **Structured Output (JSON)**: Meminta AI mengembalikan data dalam format JSON yang kaku agar bisa langsung dipetakan ke komponen React.

**Contoh Template Prompt:**
```text
Role: Senior Conversion Copywriter.
Task: Create a landing page copy for a business in the {niche} niche.
Target Audience: {target_market}
USP: {usp}

Framework: PAS (Problem, Agitation, Solution).
Output format: JSON only.
Structure: {
  "hero": { "headline": "...", "subheadline": "...", "cta": "..." },
  "features": [ { "title": "...", "description": "..." } ],
  "testimonials": [ ... ],
  "faq": [ ... ]
}
```

---

## 4. Sistem Template Modular

Untuk menghasilkan variasi desain, sistem menggunakan komponen modular yang dapat disusun ulang (plug-and-play).

### Jenis Komponen (Modules):
*   **Hero Sections**: Berbagai layout (Centered, Split, with Image/Video).
*   **Feature Blocks**: Grid, List, atau Alternating blocks.
*   **Social Proof**: Testimonial carousels, Logo clouds, Trust badges.
*   **Pricing Tables**: Tabel perbandingan paket.
*   **CTA (Call to Action)**: Banner atau popup untuk konversi.

### Implementasi:
*   Setiap komponen menerima *props* yang dihasilkan dari JSON AI.
*   Pengguna dapat mengganti "Theme" (Warna, Font) secara global melalui variabel CSS (Tailwind config).
*   Sistem memilih template secara otomatis berdasarkan "Niche" (misal: layout B2B vs layout Kreatif).
