# Consultify Asystent — wydania

Gotowe, podpisane wersje asystenta Consultify na Maca (Developer ID, notaryzacja Apple).
Kod jest w osobnym, prywatnym repozytorium. Tu są tylko paczki do pobrania i podpisany manifest aktualizacji.

- `manifest.sig.json` — koperta manifestu podpisana kluczem Ed25519 wkompilowanym w aplikację. Aplikacja odrzuca
  manifest z nieprawidłowym podpisem, z inną sumą SHA-256 paczki albo po dacie ważności.
- Paczki DMG — w zakładce Releases.
