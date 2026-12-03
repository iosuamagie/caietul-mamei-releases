# Confidențialitate · Caietul Mamei

Ultima schimbare: 3 decembrie 2026.

Caietul Mamei e o aplicație Android de rețete, făcută pentru familie. Nu are reclame, nu are conturi proprii, nu numără ce faci în ea și nu vinde nimic nimănui.

## Ce rămâne pe telefon
Rețetele, pozele, lista de cumpărături, produsele scanate, numele din „Profilul meu” și setările stau **pe telefon**. Pleacă de pe el doar în cazurile de mai jos. Codul de bare al unui produs e citit pe telefon, de cititorul de coduri al Google Play Services; la fel, scanerul de foi (Google Play Services) decupează poza pe telefon.

## Ce pleacă de pe telefon, și unde
- **Copia de siguranță în Google Drive**, doar dacă o pornești tu. Aplicația urcă un fișier cu rețetele, pozele, lista de cumpărături și setările în **folderul ascuns al aplicației** din Google Drive-ul tău (permisiunea `drive.appdata`). Aplicația nu vede și nu poate atinge celelalte fișiere din Drive. Se păstrează ultimele 2 copii. Adresa contului Google ales se ține pe telefon, ca aplicația să știe unde face copia. Nimeni în afară de tine (și Google, ca furnizor al Drive) nu are acces la copie.
- **Citirea rețetelor și a tabelelor nutriționale cu AI**, doar când o ceri tu („Fă o poză la foaie”, „Alege din galerie”, „Lipește link sau text”, „Distribuie → Caietul Mamei”, „Fă poză la tabelul nutrițional”). Pozele foii, textul lipit sau textul paginii de rețetă (la link, telefonul descarcă pagina) și numele categoriilor tale merg la un **intermediar al aplicației** (un Cloudflare Worker), care le trimite la **Google Gemini API** și întoarce rețeta citită. Folosim Gemini **cu plată**: după termenii Google pentru serviciile plătite, datele trimise nu sunt folosite la antrenarea modelelor ([termenii Gemini API](https://ai.google.dev/gemini-api/terms)). Intermediarul nu păstrează pozele, textul sau rețetele. Împreună cu cererea pleacă **codul telefonului** (Android ID, același pentru aplicație pe telefonul tău, diferit în alte aplicații), folosit doar ca să verifice că telefonul e pe lista familiei și ca să numere citirile din ziua aceea (cel mult 30 pe telefon); numărătoarea se șterge a doua zi. Codul îl vezi în Setări → „Codul telefonului”.
- **Open Food Facts** (openfoodfacts.org), ca să afle caloriile unui produs: codul de bare scanat sau numele unui ingredient. Nu se trimite nimic despre tine.
- **GitHub** (github.com), ca să afle dacă e o versiune nouă: o dată pe zi și la „Caută” din Setări, plus descărcarea actualizării. Nu se trimite nimic despre tine.
- **Trimite rețetele**: fișierul pleacă doar unde alegi tu (Quick Share, WhatsApp, e-mail…) și conține numele din „Profilul meu”.

Ca orice cerere pe internet, cele de mai sus îi arată serverului adresa IP a telefonului.

## Cum ștergi datele
- De pe telefon: dezinstalezi aplicația.
- Copiile din Google Drive: în Google Drive → Setări → Gestionează aplicațiile → Caietul Mamei → Opțiuni → „Șterge datele ascunse ale aplicației”. „Opresc copia” din aplicație oprește copiile noi, dar nu le șterge pe cele vechi.

## Întrebări
Scrie aici: <https://github.com/iosuamagie/caietul-mamei-releases/issues>.

---

## Privacy · Caietul Mamei (English summary)

Caietul Mamei is a family recipe app for Android. No ads, no analytics, no accounts of its own, no data sold or shared.

- Recipes, photos, shopping list, products and settings are stored on the device, except as listed below.
- **AI reading (only when the user asks for it):** recipe photos, pasted text or the text of a recipe web page, the user's category names, and nutrition-label photos are sent to the app's own relay (a Cloudflare Worker) and from there to the paid Google Gemini API, which returns the structured recipe. Under Google's terms for paid services, this data is not used to train models. The relay does not store photos, text or recipes. Each request carries the device's Android ID (app-scoped), used only to check that the phone is on the family's allowed list and to count that day's requests (max 30 per phone); the count is deleted the next day.
- **Google Drive backup (optional, user-initiated):** the app uses the `drive.appdata` scope to store backup files in the app's hidden folder in the user's own Google Drive. It cannot see any other Drive files. The last 2 backups are kept. The chosen account address is stored on the device. Backup data is not shared with anyone.
- **Open Food Facts:** barcodes and ingredient names are sent to look up nutrition values. No personal data is sent.
- **GitHub:** a daily check for app updates and the update download. No personal data is sent.
- **Sharing recipes:** the file goes only where the user chooses.
- **Deleting data:** uninstall the app. Drive backups can be deleted in Google Drive → Settings → Manage apps → Caietul Mamei → Options → "Delete hidden app data".
- Contact: <https://github.com/iosuamagie/caietul-mamei-releases/issues>.
