 # UpNews Privacy Policy — Android

  Last updated: 9 September 2026

  ## Data controller

  South Desert Studio, Almería, Spain — `hola@southdesertstudio.com`

  This policy covers the Android application published on Google Play as
  `com.southdesertstudio.upnewsapp`. The iOS application is covered by its own policy. It is written
  to comply with Regulation (EU) 2016/679 (GDPR) and Spanish data protection law.

  ## Summary
  
  UpNews requires no account, shows no advertising and contains no analytics or crash-reporting
  software. Almost everything the app derives stays on your device. Three things do leave it, and they
  are set out explicitly below.

  ## Permissions the app requests

  | Permission | Why | When |
  |---|---|---|
  | `INTERNET`, `ACCESS_NETWORK_STATE` | Fetch news, weather and topic content | Always required |
  | `ACCESS_COARSE_LOCATION` | Approximate local weather | Foreground only, after an explicit action |
  | `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Keep a spoken briefing playing when you
  leave the screen | Only during a briefing you started |
  | `WAKE_LOCK` | Prevent the device sleeping mid-briefing | Only during a briefing you started |

  UpNews does not request precise location, background location, notification posting, exact alarms,
  boot completion, contacts, camera, microphone, phone state or storage access.

  ## What leaves your device

  **1. Approximate coordinates.** When you use a location-dependent feature, your coarse location is   
  **rounded to two decimal places — roughly 1.1 km — before it is sent**, and only then transmitted to
  the UpNews service to obtain local weather. No coordinate history or movement track is created.

  **2. Your IP address, in a fallback case only.** If location is unavailable after three consecutive
  attempts, the app asks the third-party service `ipwho.is` to estimate an approximate area from your
  IP address. That service receives your IP address. If you never grant location or the fallback never
  triggers, this request never happens.

  **3. Connection metadata.** Like any HTTPS request, contacting the UpNews service, the content
  providers or `ipwho.is` reveals your IP address to them at network level. This is inherent to
  internet communication and not something the app adds.

  ## What never leaves your device

  Sensor readings, motion and pressure data, Smart Elevator aggregates, briefing audio, your reading   
  history and your preferences are never transmitted. Requests to content providers carry no sensor
  data, no location history and no advertising identifier.

  ## Device sensors and Smart Elevator
  
  Smart Elevator reads linear acceleration, gravity and, when available, barometric pressure through
  Android's standard `SensorManager`. Raw samples exist only in memory and are discarded when the
  feature stops; only bounded aggregates are stored locally.

  ## News, weather and editorial content

  Content comes from the providers listed in the app's Sources screen and from the UpNews service.
  Opening an article hands you to your external browser and to that third party, whose own terms and
  privacy policy then apply. UpNews embeds no WebView and sets no cookies of its own.

  ## Spoken briefing and notifications

  The briefing uses the text-to-speech engine already installed on your device. Its audio is stored in 
  app-private space, excluded from backup, and deleted when the briefing ends, is invalidated, or
  after six hours. The playback notification carries a fixed internal action only — never article
  text, coordinates or URLs.

  ## Legal bases (GDPR Article 6)

  | Processing | Legal basis |
  |---|---|
  | Delivering news, weather and topic content you request | Art. 6(1)(b) — performance of the service you
  asked for |
  | Using approximate location for local weather | Art. 6(1)(a) — your consent, given through the Android
  permission and revocable at any time |
  | IP-based fallback location | Art. 6(1)(f) — legitimate interest in providing the feature when the
  permission path fails, limited to an approximate area |
  | Keeping the app secure and functioning | Art. 6(1)(f) — legitimate interest |

  ## Recipients

  - **Cloudflare**, as infrastructure provider of the UpNews service.
  - **`ipwho.is`**, only in the fallback case described above.
  - **The content providers** listed in the Sources screen, when their content is fetched.
  - **Your browser and the destination website**, when you open a link.

  UpNews does not sell or share personal data, and creates no advertising or marketing profile.
  
  ## International transfers

  The UpNews service runs on Cloudflare's global network, so a request may be processed on
  infrastructure outside the European Economic Area. Such transfers rely on the safeguards
  Cloudflare provides for its platform, including the European Commission's standard contractual
  clauses where applicable.

  ## Retention

  The UpNews service creates no user account and keeps no request history linked to you. Locally,      
  preferences, bounded aggregates and content caches remain on the device until overwritten by normal
  use or until you uninstall the app. Automatic backup and device-to-device transfer are disabled, so
  Android does not copy this data to cloud backup.

  ## Your rights

  Under the GDPR you may request access, rectification, erasure, restriction of processing, objection
  and portability, and you may withdraw consent at any time. Write to `hola@southdesertstudio.com`.

  Because the app holds no account and stores your data on your own device, the fastest way to erase
  everything is to revoke permissions in Android Settings and uninstall the app.

  If you believe your rights have been breached you may complain to the Spanish supervisory authority,
  the **Agencia Española de Protección de Datos** (`www.aepd.es`), or to the authority of your country
  of residence.

  ## Features currently disabled

  The published build ships with on-device translation and free web scraping switched off. If a
  disabled feature is enabled in a future version, this policy will be updated before that version is
  released.

  ## Children
  
  UpNews is not directed to children and does not knowingly collect data from children.

  ## Changes

  Material changes will appear here with a new effective date.

  También lo tienes como fichero, idéntico al del repo (sha256 33e4912507… en ambos):

  /private/tmp/claude-501/-Users-hrms--Macbook-Pro--Development-upnews-android/a2a8645a-03d5-40fe-ad58-f15c8
  c91c232/scratchpad/privacy-android.md

  Sin front matter de Jekyll a propósito — así se ve bien tanto en la vista normal de GitHub como servido
  por Pages. Si usas un tema de Jekyll y quieres que herede el layout, añade arriba:

  ---

