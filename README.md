# Laporan: Aplikasi Klien AI Multi-Model

**Nama:** Jaffna Naufal Safaraz  
**NPM:** 41155050240003

## 1. Deskripsi

Aplikasi chat AI berbasis React Native (Expo) dengan konsep BYOK (Bring Your Own Key): pengguna memasukkan API Key miliknya sendiri. Aplikasi menyediakan pilihan model GPT, Claude, dan Gemini. API Key disimpan terenkripsi di perangkat, dan riwayat obrolan disimpan di SQLite.

## 2. Teknologi

| Teknologi | Fungsi |
|---|---|
| React Native + Expo (TypeScript) | Kerangka aplikasi |
| expo-secure-store | Menyimpan API Key secara terenkripsi |
| expo-sqlite | Menyimpan riwayat obrolan |
| Vercel AI SDK | Menghubungkan ke OpenAI, Anthropic, dan Google |
| react-native-markdown-display | Menampilkan jawaban berformat |
| expo-clipboard | Menyalin blok kode |

## 3. Struktur Folder

```
App.tsx
src/
  components/MarkdownMessage.tsx
  constants/models.ts
  db/database.ts
  screens/ChatScreen.tsx
  screens/SettingsScreen.tsx
  services/aiClient.ts
  services/keyStorage.ts
  types/chat.ts
```

## 4. Cara Menjalankan

```
npx create-expo-app@latest klien-ai --template blank-typescript
cd klien-ai
npx expo install expo-sqlite expo-secure-store expo-clipboard react-native-safe-area-context
npm install ai @ai-sdk/openai @ai-sdk/anthropic @ai-sdk/google react-native-markdown-display punycode
```

Salin `App.tsx` dan folder `src/` ke dalam proyek, lalu jalankan:

```
npx expo start -c
```

Scan QR code memakai Expo Go.

## 5. Kendala dan Solusi

| Kendala | Solusi |
|---|---|
| `cd Desktop` gagal: path tidak ditemukan | Proyek dibuat di folder pengguna |
| Android Bundling failed: modul `punycode` tidak ada | `npm install punycode`, lalu `npx expo start -c` |
| Gemini 3.8 Flash sedang sibuk (high demand) | Mencoba lagi atau memakai model yang lebih ringan |

## 6. Bukti Screenshot

### 6.1 Server Expo berjalan (QR code di Command Prompt)
<img src="screenshots/1-terminal.jpeg" alt="Server Expo" width="500">

### 6.2 Halaman pengaturan API Key
<img src="screenshots/2-apikeys.jpeg" alt="API Keys" width="250">

### 6.3 AI berhasil menjawab
<img src="screenshots/3-jawaban.jpeg" alt="Jawaban AI" width="250">

## 7. Kesimpulan

Aplikasi berhasil dijalankan lewat Expo Go dan mendapat jawaban dari model AI. Pengembangan berikutnya: banyak utas obrolan, streaming jawaban, dan pembuatan APK. Model GPT dan Claude memerlukan API Key masing-masing untuk diuji.
