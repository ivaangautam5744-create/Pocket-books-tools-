Pocket Books Tools — Android project v2.0

v2.0 catalog and text-integrity updates:
- Increased the Gutendex pagination window to 20 pages so category searches can collect up to 200 eligible distinct records where the source has enough matches. Records without a plain-text/HTML text file are excluded.
- Added explicit per-book text-source status: a source link is not labelled as a downloaded full text until the reader fetches and saves it.
- After a text is fetched and saved, the app labels it as downloaded and length-checked, while explicitly not claiming that this proves completeness against the original printed edition.
- Kept Hindi Wikisource results separate from English Gutenberg fallback. Hindi Wikisource chapter aggregation and title matching are used when opening a book; unavailable texts remain clearly unavailable rather than being presented as complete.
- Existing category de-duplication and 200-item maximum remain in place.

Important accuracy and copyright limits:
- 200 is a per-category maximum/target, not a guaranteed count. The count depends on the live catalogue, category coverage, internet/API availability, and whether each record has an accessible text file.
- No app can truthfully guarantee 200 complete books in every category from the currently configured sources. Some Hindi Wikisource entries are pages/sections or chapter collections; a 1,500-character check is not proof of a complete edition.
- Project Gutenberg rights vary by country. Its books are generally public domain in the United States; verify territorial rights before redistributing bundled copies in India. Copyrighted books are not unlocked or bundled.
- Comics scans depend on Archive.org item availability and access restrictions; a catalogue result is not proof that all comic pages can be embedded.

Validation:
- Inline JavaScript extracted from index.html passed Node.js syntax checking.
- ZIP integrity checked after packaging.
- Source-level validation only. Android SDK/Gradle and a connected physical Android device are not available here; APK compilation and real-device testing have not been performed.

Build APK:
1. Open PocketBooksToolsAndroid in Android Studio with Android SDK Platform 35 installed.
2. Allow Gradle sync.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Debug APK output: app/build/outputs/apk/debug/app-debug.apk
