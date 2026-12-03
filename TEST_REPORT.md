# Laporan Pengujian Aplikasi LockMath (`mathlockv2`)

- **Tanggal Pengujian**: 2–3 Desember 2026
- **Versi Aplikasi**: `7.1.0+12` (`pubspec.yaml`)
- **Lingkungan**: Windows (`d:\Documents\flutter\project\mathlockv2`)
- **Emulator Android Terhubung (`adb devices`)**: `emulator-5554` (`sdk_gphone16k_x86_64`, Android 17 / API 37)

---

## 1. Ringkasan Eksekutif

| Kategori Pengujian | Perintah / Target | Status | Hasil |
| :--- | :--- | :--- | :--- |
| **Analisis Statis Dart/Flutter** | `flutter analyze` | ⚠️ Warning (Exit 1) | 0 error, **2 unused code warnings** |
| **Unit & Widget Test Flutter** | `flutter test --reporter expanded` | ✅ Lulus | **16 / 16 test lulus** |
| **Unit Test Gradle (Global)** | `.\gradlew.bat testDebugUnitTest` | ❌ Gagal Konfigurasi | Error cross-drive root (`D:\` vs `C:\`) pada `:google_mobile_ads` |
| **Kompilasi Kotlin Modul `:app`** | `.\gradlew.bat :app:compileDebugKotlin` | ❌ Terhenti | Gradle daemon crash (`pid: 30944`) saat eksekusi |
| **Pengujian E2E Penelitian (Emulator)** | `emulator-5554` (Android 17 / API 37) | ⚠️ Lulus Bersyarat (Temuan Kritis) | Core lock, M2 re-lock (3 dtk), M4 forced-exit, `FLAG_SECURE`, BootReceiver & SQLite v4 berjalan; ditemukan **bug bypass Back button di Android 16+/17** & **kolom analitik `sessionId`/`isRetry` belum terisi** |

---

## 2. Detail Hasil Pengujian

### 2.1 Analisis Statis (`flutter analyze`)

Ditemukan **0 error**, namun terdapat **2 warning** yang menyebabkan `flutter analyze` keluar dengan kode `1`:

1. **`lib/screens/lock_route_screen.dart:61:16`** (`unused_element`)
   - **Pesan**: `The declaration '_onSessionEnded' isn't referenced. Try removing the declaration of '_onSessionEnded'`
   - **Keterangan**: Method `_onSessionEnded` didefinisikan untuk mencatat log `forced_exit` / `screen_off`, tetapi belum dipanggil di mana pun pada `LockRouteScreen`.
2. **`lib/screens/math_lock_screen.dart:161:7`** (`unused_field`)
   - **Pesan**: `The value of the field '_refreshCount' isn't used. Try removing the field, or using it`
   - **Keterangan**: Field `_refreshCount` di-increment di `_refreshQuestion()`, tetapi nilainya belum dipakai atau dikirim ke event log.

---

### 2.2 Pengujian Unit & State Flutter (`flutter test`)

Seluruh **16 test** pada 4 berkas pengujian berjalan sukses (`All tests passed!`):

#### A. `test/app_state_native_sync_test.dart` (1 test — ✅ Lulus)
- **`startup mengirim daftar lock gabungan ke native, bukan list kosong`**: Memverifikasi bahwa saat startup, `AppState` menggabungkan daftar aplikasi terkunci dari `SharedPreferences` dan native channel, serta tidak menimpa daftar native dengan list kosong.

#### B. `test/settings_sync_conflict_test.dart` (5 test — ✅ Lulus)
- Menguji fungsi `shouldApplyRemoteSettings` untuk penyelesaian konflik sinkronisasi Supabase:
  1. Cloud yang lebih lama tidak menimpa pengaturan lokal.
  2. Cloud yang lebih baru boleh menimpa pengaturan lokal.
  3. Cloud tanpa timestamp tidak menimpa lokal yang sudah berubah.
  4. Cloud tanpa timestamp tetap diterapkan pada instalasi baru (`localUpdatedAt == 0`).
  5. Timestamp yang sama tetap diterapkan.

#### C. `test/widget_test.dart` (1 test — ✅ Lulus)
- **`AppState initializes with default values`**: Memastikan nilai default `masterLockEnabled = true`, `difficultyLevel = 1`, `isDarkTheme = true`, dan `isPremium = true` (karena `AppConfig.enablePremiumRestrictions = false`).

#### D. `test/math_lock_core_test.dart` (9 test baru — ✅ Lulus)
Ditambahkan dalam sesi pengujian ini untuk menguji logika inti aplikasi:
1. **`generateQuestion` Level 0 (SD)**: 50 iterasi menghasilkan soal aritmatika (`+`, `-`, `×`) valid dengan jawaban `int >= 0`.
2. **`generateQuestion` Level 1 (SMP)**: 50 iterasi menghasilkan soal perkalian + tambah/kurang yang hasil hitungnya cocok.
3. **`generateQuestion` Level 2 (SMA)**: 50 iterasi menghasilkan soal pangkat, akar kuadrat, atau operasi campuran valid.
4. **`generateQuestion` Level 3 (PT/Pakar)**: 50 iterasi menghasilkan persamaan aljabar `Cari x: a(x + b) + c = d(x + e)` dengan nilai `x` non-trivial (`-12..12`, bukan `0`, `1`, `-1`).
5. **`UnlockEvent.toMap()` & `fromMap()`**: Memastikan seluruh field termasuk `relockIntervalMinutes`, `lockReason`, `isRetry`, dan `forcedExit` terserialisasi dan terbaca kembali secara akurat.
6. **`UnlockEvent.fromMap()` legacy fallback**: Memastikan row SQLite lama tanpa kolom baru tetap terbaca aman (`relockIntervalMinutes = 0`, `lockReason = 'initial'`, `isSynced = false`).
7. **`AppLockNativeService` fallback aman**: Memastikan pemanggilan `checkUsagePermission()`, `checkOverlayPermission()`, `checkBatteryOptimizationPermission()`, dan `getLockedApps()` tidak crash saat channel native tidak tersedia (`MissingPluginException`).
8. **`AppLockNativeService.updateLockedApps`**: Memastikan format payload MethodChannel (`apps`, `difficulty`, `relockIntervalMinutes`) terkirim sesuai kontrak ke native.
9. **`AppConfig`**: Memastikan flag produksi (`enableAppLock = true`, `enableAds = false`, `enablePremiumRestrictions = false`) sesuai konfigurasi aktif.

---

### 2.3 Pengujian Build & Kompilasi Android (`Gradle`)

1. **`.\gradlew.bat testDebugUnitTest`** — ❌ Gagal pada tahap konfigurasi:
   - Error pada subproyek `:google_mobile_ads:testDebugUnitTest`:
     `this and base files have different roots: D:\Documents\flutter\project\mathlockv2\build\google_mobile_ads and C:\Users\Dimas Firmansyah\AppData\Local\Pub\Cache\hosted\pub.dev\google_mobile_ads-5.3.1\android.`
   - **Penyebab**: Proyek berada di drive `D:\`, sedangkan Pub Cache berada di drive `C:\` (keterbatasan Gradle path relativization di Windows lintas drive).
2. **`.\gradlew.bat :app:compileDebugKotlin`** — ❌ Gagal saat eksekusi:
   - Gradle build daemon (`pid: 30944`) berhenti/crash mendadak (`Gradle build daemon disappeared unexpectedly`).
   - Ditemukan juga peringatan kompatibilitas Gradle/Kotlin:
     - Gradle `8.14.0`, AGP `8.11.1`, dan Kotlin `2.2.20` mendapat peringatan dukungan Flutter di masa mendatang.
     - `android/app/build.gradle.kts:28:9`: `'jvmTarget: String' is deprecated`.

---

## 3. Pengujian Live pada Emulator Android (Kebutuhan Penelitian)

Pengujian dilakukan langsung pada **`emulator-5554`** (`sdk_gphone16k_x86_64`, **Android 17 / API 37**) dengan package `com.danibaret014.mathlock` yang sudah terinstal. Izin `GET_USAGE_STATS`, `SYSTEM_ALERT_WINDOW`, `POST_NOTIFICATIONS`, serta pengecualian optimasi baterai (`deviceidle whitelist`) diberikan via `adb`, lalu `com.android.settings` dikonfigurasi sebagai aplikasi target terkunci (`difficulty_level = 0`, `relock_interval_minutes = 0` untuk mode uji 3 detik).

### 3.1 Matriks Hasil Pengujian Mekanisme Penelitian

| Skenario Uji | Status | Bukti / Hasil Observasi |
| :--- | :--- | :--- |
| **1. Boot Auto-Start (`BootReceiver`) & Foreground Service (`specialUse`)** | ✅ Lulus | Broadcast `QUICKBOOT_POWERON` ke `.BootReceiver` berhasil menjalankan `AppLockService` sebagai foreground service (`isForeground=true`, `foregroundId=1001`, `types=0x40000000` / `specialUse`, channel `cobalt_fortress_channel`). |
| **2. Ketahanan Anti-Kill (`am kill`)** | ✅ Lulus | Setelah `adb shell am kill com.danibaret014.mathlock`, `AppLockService` tetap hidup (`isForeground=true`, `flags=ONGOING_EVENT\|NO_CLEAR\|FOREGROUND_SERVICE`). |
| **3. Deteksi Foreground 500ms & Initial Lock** | ✅ Lulus | Saat `com.android.settings/.Settings` dibuka, `AppLockService` langsung mendeteksi (`Target locked app detected: com.android.settings`) dan menampilkan `MathChallengeActivity` di atas Settings tanpa duplikasi (`Skip re-trigger`). |
| **4. Keamanan Layar (`FLAG_SECURE`)** | ✅ Lulus | `dumpsys window windows` pada `MathChallengeActivity` menunjukkan flag `SECURE` aktif (`fl=LAYOUT_IN_SCREEN SECURE ...`), sehingga screenshot & preview di Recent Apps terblokir. |
| **5. Anti-Bypass Tombol Back (`KEYCODE_BACK`)** | ❌ **GAGAL (Bug Kritis)** | Pada Android 17 (API 37, `targetSdk 36`), menekan tombol Back (`input keyevent 4`) **langsung menutup `MathChallengeActivity`** dan mengembalikan user ke `com.android.settings/.Settings`! Selain itu, `AppLockService` tetap menahan `lastLockedPackage = com.android.settings` dan mencetak `Already locked: com.android.settings. Skip re-trigger.` setiap 500ms sehingga target app dapat dipakai bebas tanpa menjawab soal. |
| **6. Penyelesaian Soal & Unlock (`MathLockScreen`)** | ✅ Lulus | Soal `14 - 12 = 2` dijawab via keypad UI dan `SUBMIT JAWABAN` → `MathChallengeActivity` ditutup dan akses ke `Settings` terbuka. |
| **7. Re-Lock Intra-Sesi (M2 — 3 Detik Dev Mode)** | ✅ Lulus | `MathChallenge` mengirim broadcast `Session timer armed for com.android.settings (re-lock in 3 sec [DEV])`, `AppLockService` memasang deadline, dan tepat ~3,3 detik kemudian memicu `RE-LOCK intra-session: com.android.settings (session limit hit)` serta memunculkan `MathChallengeActivity` kembali. |
| **8. Forced-Exit (M4 — Gagal/Timeout 3 Soal)** | ✅ Lulus | Saat 3 soal × 3 percobaan × 10 detik habis (`durationMs = 90030`), `MathLockScreen` mengeksekusi `_handleLockout()` (`exitToHome`) dan mencatat event gagal dengan `forcedExit = 1`. |
| **9. Logging SQLite v4 (`cobalt_fortress.db`)** | ⚠️ Lulus Bersyarat | Database versi `4` terbentuk dengan 17 kolom termasuk `relockIntervalMinutes` dan 2 row event tercatat. **Namun** ditemukan kekurangan data analitik penelitian (lihat Temuan #2 di bawah). |

---

### 3.2 Temuan Kritis untuk Validitas Data & Keamanan Penelitian

1. **Bug Kritis: Bypass Kunci via Tombol/Gestur Back pada Android 16+/17 (`MathChallengeActivity.kt`)**
   - **Penyebab**: `MathChallengeActivity` masih mengandalkan `@Deprecated override fun onBackPressed()` (`MathChallengeActivity.kt:92`). Pada `targetSdk 36` (Android 16/17) dengan *Predictive Back* aktif secara default, `onBackPressed()` tidak dipanggil oleh sistem sehingga gestur/tombol Back langsung menutup layar kunci.
   - **Dampak Penelitian**: Responden yang memakai HP Android 16+ bisa melewati friksi kognitif hanya dengan menekan tombol/gestur Back tanpa pernah menyelesaikan soal, sementara `AppLockService` mengira layar kunci masih tampil.
   - **Solusi**: Implementasikan `OnBackInvokedCallback` (untuk Android 13+ / API 33+) dan `PopScope(canPop: false)` di sisi Flutter (`MathLockScreen`), serta reset `lastLockedPackage` jika `MathChallengeActivity` terhenti tanpa `is_unlocked = true`.

2. **Ketidaklengkapan Metadata Analitik Event di `MathLockScreen.dart`**
   - Hasil inspeksi langsung `cobalt_fortress.db` menunjukkan:
     - Row 1 (Forced-Exit): `success=0, attempts=0, durationMs=90030, lockReason='initial', forcedExit=1, isRetry=0, relockIntervalMinutes=15`
     - Row 2 (Unlock Sukses setelahnya): `success=1, attempts=1, durationMs=16479, lockReason='initial', forcedExit=0, isRetry=0, relockIntervalMinutes=15`
   - **Temuan**:
     - `sessionId` bernilai string kosong (`''`) pada kedua row karena `_handleLockout()` dan `_onSubmit()` di `lib/screens/math_lock_screen.dart` belum meneruskan `sessionId: widget.sessionId`.
     - `isRetry` tetap `0` padahal Row 2 adalah percobaan ulang tepat setelah Forced-Exit (Row 1).
     - `lockReason` selalu `'initial'` (belum membedakan event yang dipicu oleh `'relock'` intra-sesi vs `'initial'`).

3. **Sinkronisasi `relockIntervalMinutes` Dual-Preferences**
   - `AppLockService` / `MathChallengeActivity` membaca `relock_interval_minutes` dari `app_lock_prefs.xml` (native), sedangkan `MathLockScreen` membaca dari `FlutterSharedPreferences` (`PreferencesService().getRelockInterval()`). Selama user mengubah interval lewat `SettingsScreen` (`AppState.setRelockInterval()`), keduanya sinkron; namun jika salah satu berubah terpisah, nilai log dan timer native dapat berbeda.

---

### 3.3 Cakupan yang Belum Teruji di Emulator
- Alur Login Supabase (Email/Password & Google Sign-In) serta sinkronisasi cloud `user_settings` dan `unlock_events` (memerlukan kredensial akun uji).
- Uji UI `SettingsScreen` & `PermissionWizard` secara penuh pasca-login (termasuk perubahan warna ikon baterai hijau `#10B981`).
- Uji `BOOT_COMPLETED` pasca-reboot emulator penuh (yang diuji adalah `QUICKBOOT_POWERON` ke `BootReceiver`).

---

## 4. Rekomendasi Tindak Lanjut (Prioritas Penelitian)

1. **[Prioritas Tinggi — Keamanan] Perbaiki Blokir Tombol Back di Android 16+/17**:
   - Daftarkan `OnBackInvokedCallback` di `MathChallengeActivity.kt` (API 33+) dan bungkus `MathLockScreen` dengan `PopScope(canPop: false)` agar tombol/gestur Back tidak bisa menutup layar kunci.
2. **[Prioritas Tinggi — Data Penelitian] Lengkapi Field `sessionId`, `lockReason`, dan `isRetry` pada `UnlockEvent`**:
   - Teruskan `sessionId: widget.sessionId` di `_onSubmit()` dan `_handleLockout()` pada `lib/screens/math_lock_screen.dart`.
   - Tandai `lockReason = 'relock'` saat lock dipicu oleh intra-session timer, dan hitung `isRetry = true` bila event sebelumnya untuk package yang sama berakhir `forcedExit = true`.
3. **[Kebersihan Kode] Bersihkan 2 warning `flutter analyze`**:
   - Gunakan atau hapus `_onSessionEnded` di `lib/screens/lock_route_screen.dart`.
   - Gunakan atau hapus `_refreshCount` di `lib/screens/math_lock_screen.dart`.
4. **[Opsional Windows] Atasi isu Gradle lintas drive**:
   - Samakan drive proyek dan `PUB_CACHE` (misal ke `D:\`) bila ingin menjalankan `.\gradlew.bat testDebugUnitTest` lintas plugin.

