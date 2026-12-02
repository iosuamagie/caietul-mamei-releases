# Confidențialitate · Caietul Mamei

Ultima schimbare: 2 decembrie 2026.

Caietul Mamei e o aplicație Android de rețete, făcută pentru familie. Nu are reclame, nu are conturi proprii, nu numără ce faci în ea și nu vinde nimic nimănui.

## Ce rămâne pe telefon
Rețetele, pozele, lista de cumpărături, produsele scanate, numele din „Profilul meu” și setările stau **doar pe telefon**. Codul de bare al unui produs e citit pe telefon, de cititorul de coduri al Google Play Services.

## Ce pleacă de pe telefon, și unde
- **Copia de siguranță în Google Drive**, doar dacă o pornești tu. Aplicația urcă un fișier cu rețetele, pozele, lista de cumpărături și setările în **folderul ascuns al aplicației** din Google Drive-ul tău (permisiunea `drive.appdata`). Aplicația nu vede și nu poate atinge celelalte fișiere din Drive. Se păstrează ultimele 2 copii. Adresa contului Google ales se ține pe telefon, ca aplicația să știe unde face copia. Nimeni în afară de tine (și Google, ca furnizor al Drive) nu are acces la copie.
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

- Recipes, photos, shopping list, products and settings are stored only on the device.
- **Google Drive backup (optional, user-initiated):** the app uses the `drive.appdata` scope to store backup files in the app's hidden folder in the user's own Google Drive. It cannot see any other Drive files. The last 2 backups are kept. The chosen account address is stored on the device. Backup data is not shared with anyone.
- **Open Food Facts:** barcodes and ingredient names are sent to look up nutrition values. No personal data is sent.
- **GitHub:** a daily check for app updates and the update download. No personal data is sent.
- **Sharing recipes:** the file goes only where the user chooses.
- **Deleting data:** uninstall the app. Drive backups can be deleted in Google Drive → Settings → Manage apps → Caietul Mamei → Options → "Delete hidden app data".
- Contact: <https://github.com/iosuamagie/caietul-mamei-releases/issues>.
