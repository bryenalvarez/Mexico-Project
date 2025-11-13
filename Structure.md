1) Tech stack (chosen > why > compared to common alternatives)
   Language/UI: Kotlin + Jetpack Compose
   Why: Native performance on low-end Android, coroutine support, great accessibility; Compose reduces layout bugs and accelerates iteration.
   Alt: Flutter/React Native → faster cross-platform, but weaker access to Android’s on-device speech, higher app size, and more battery/network overhead.

Speech: Android SpeechRecognizer (on-device) + Google Cloud Speech/TTS (online fallback)
Why: Works offline/low-connectivity; es-MX models & high-quality TTS when online. Cache prompts for predictable narration.
Alt: Azure/AWS → strong cloud ASR/TTS, but worse offline story and added cost; Vosk/PocketSphinx → offline but lower accuracy/noise robustness.

Storage: Room/SQLite (+ WorkManager for background sync)
Why: True offline-first; controlled writes/reads; sync later on Wi-Fi.
Alt: Firebase-only → simpler backend but unreliable in spotty data; higher data cost & privacy concerns.

Networking: Retrofit/OkHttp
Why: Small footprint, resilient timeouts/retries; familiar in Android.
Alt: GraphQL/Apollo → flexible schema, but heavier runtime & caching complexity.

Architecture: MVVM + Repository + Single-Activity/Navigation Compose
Why: Testable, clear state ownership, back-stack is simple.
Alt: MVP/MVI → viable; MVI adds boilerplate and can be heavy for junior team.

Analytics (local-first): file-based event logger (CSV/JSON) for TCT/TER + lightweight upload later
Why: Works offline and preserves privacy by default.
Alt: Firebase Analytics → easy dashboards but continuous network usage; not ideal during field pilots.

2) App structure (modules, folders, responsibilities)
   com.example.laborapp
   ├─ data/
   │  ├─ model/       # Job, Contract, Receipt, User
   │  ├─ local/       # Room DB, DAOs, Migrations
   │  ├─ remote/      # Retrofit services, DTOs
   │  └─ repository/  # Single source of truth (local <-> remote)
   ├─ core/           # Result<E>, NetworkMonitor, Permissions, Haptics, WorkManager tasks
   ├─ multimodal/
   │  ├─ VoiceManager.kt        # speak(), listen(), caching, noise gating
   │  ├─ VoiceCommandRouter.kt  # "Aplicar", "Más detalles" → intents
   │  └─ PromptLibrary.kt       # reusable narrated strings (es-MX, Nahuatl roadmap)
   ├─ ui/
   │  ├─ components/   # JobCard, BenefitChips, MicFAB, ConfirmSheet
   │  ├─ screens/      # Welcome, JobList, JobDetails, ApplyConfirm, Receipts, ReportIssue, Profile, Settings
   │  └─ theme/        # Colors, typography, icon set
   └─ MainActivity.kt  # NavHost, bottom nav (Inicio, Perfil, Contratos, Buscar)


3) Core features (single app; which use speech and how)
   A. Find & Evaluate Jobs
   Visual: Job cards with crop icon, pay/day, hours, benefits chips, Verificado badge; filters (crop, min pay, benefits).
   Speech assist: Mic FAB → commands:
   “Buscar [cultivo]”, “Filtrar por beneficios”, “Más detalles”, “Siguiente/Anterior”.
   Narration on focus: “Uva, 350 pesos por jornada, 8 horas, con agua y beneficios.”
   Reasoning: Icons + big numbers are fastest to scan; speech adds hands-free/low-literacy support and confirmation.
   Compare: pure speech = slow in lists & noisy fields; pure text = excludes non-readers.
   B. Apply & Confirm Contract
   Visual: Primary button Aplicar (Verificado) → bottom sheet checklist (pago, horas, transporte, agua) → big Confirmar.
   Speech assist: “Aplicar”, “Repite términos”, “Confirmar”, “Cancelar”; TTS reads the terms before final commit.
   Safety: Two-step confirm + haptics + color change; offline queue if no data.
   Compare: Auto-submit by voice is risky (false positives in noise); text-only lacks read-back for informed consent.
   C. View/Verify Pay Receipt & Report Issue
   Visual: Large amount, date, employer icon, authenticity badge (QR/code); Compartir por WhatsApp; Reportar problema wizard.
   Speech assist: “Leer recibo”, “Compartir por WhatsApp”, “Reportar problema [categoría]”.
   Evidence: Export PDF/PNG; receipts & reports cached; sync later.
   Compare: Chat-style receipts look casual and reduce trust; this layout prioritizes legibility and verification.
   Global voice map (es-MX examples):
   “Ayuda”, “Atrás”, “Abrir perfil”, “Cambiar idioma”, “Subir/Bajar” (scroll).
   Noise gating: hide/disable mic when ambient dB is high; suggest tapping instead.

4) Data model (Room entities)
   Job(id, crop, location, payPerDay, hours, benefits[], verified:Boolean, updatedAt)
   Contract(id, jobId, userId, termsJson, status:{PENDING,SUBMITTED,SIGNED}, createdAt, queued:Boolean)
   Receipt(id, contractId, amount, date, employerName, verified:Boolean, exported:Boolean)
   User(id, displayName, languages[], literacyLevel?, homeVillage?)

5) Offline-first & sync strategy
   Writes: Local-first into Room; mark queued=true.
   Sync: WorkManager batches when on Wi-Fi/charging; exponential backoff; merge by server version.
   Speech: Cache common TTS prompts; fall back to on-device TTS if Cloud absent.
   Privacy: Pseudonymous IDs; user can export/delete logs; no PII in analytics.

6) Build sequence (concrete, sprintable)
   Sprint 0 (Setup)
   Android Studio project (Kotlin, Compose, Material3).
   Add Room, Retrofit, WorkManager, Permissions, TTS/STT dependencies.
   Create base NavHost + bottom nav.
   Sprint 1 (Storage & Mock Data)
   Implement Room schema (Job/Contract/Receipt/User) + DAOs + Repository.
   Seed mock JSON → Room.
   Event logger (CSV/JSON) with log(event, ts, payload).
   Sprint 2 (Jobs & Filters + TTS Summaries)
   JobList with cards, filters, empty/error states.
   Long-press or focus → TTS reads job summary.
   Add MicFAB; wire minimal commands: “Más detalles”, “Siguiente/Anterior”.
   Sprint 3 (Job Details & Apply Flow)
   JobDetails with benefit chips & large pay.
   ApplyConfirm bottom sheet with checklist, two-step confirm + haptics.
   Create Contract(PENDING, queued=true) locally; toast/banner “Pendiente de envío”.
   Voice: “Aplicar”, “Repite términos”, “Confirmar/Cancelar”.
   Sprint 4 (Receipts & Reporting)
   Receipts list + detail screen; authenticity badge; export PDF/PNG.
   ReportIssue wizard (category, notes, photo).
   Voice: “Leer recibo”, “Compartir por WhatsApp”, “Reportar problema [categoría]”.
   Sprint 5 (Sync & Robust Speech)
   WorkManager upload for contracts/reports; retry & conflict handling.
   VoiceCommandRouter intent map; ambient-noise gating; prompt caching.
   Settings: language toggle, data-export/delete.
   Sprint 6 (Pilot & Instrumentation)
   Auto-timestamp TCT (start/end) per task; TER (backtracks, invalid taps, ASR misfires).
   In-app SUS after task block; store locally.
   Run n=3–5 pilot; fix hotspots; prepare study build.

7) Reasoning summary (why this approach wins)
   Single multimodal app minimizes cognitive load and training, lets users switch modalities per context (bus vs field), and halves maintenance relative to two apps.
   Offline-first is essential for rural connectivity; cloud speech becomes an enhancer, not a dependency.
   Two-step, narrated confirmations directly support informed consent and reduce voice-recognition errors.
   Room + WorkManager provides durable, recoverable operations; Retrofit is small and resilient.
   Compose + MVVM accelerates changes as interview insights arrive; state is predictable and testable.

8) Risks & mitigations
   Noisy environments / accent variance: noise gating, confirmation step, on-device fallback models.
   Device constraints (RAM/CPU): cache small audio, lazy list rendering, avoid heavy images.
   Trust & safety: verified badges, transparent terms read-back, easy reporting, minimal PII collection.



Install before class :

Install Android Studio (latest stable, Hedgehog+)
https://developer.android.com/studio
During setup, make sure these SDKs are checked:
Android SDK Platform 34 or 35
Android SDK Build-Tools 34.0.0+
Android Emulator
Android Virtual Device (AVD) for Pixel 5 / 6 or low-RAM device (2 GB RAM, Android 11+)
Verify with:
Preferences → Appearance → System Settings → SDK Manager
“Android API Level 34” should be installed.


