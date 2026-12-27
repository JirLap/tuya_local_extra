# Tuya Local 2026.12.3 pro výměnu v HAOS

Tento balíček používá stávající doménu `tuya_local` a vychází z Tuya Local
2026.12.1. Je určený pro Home Assistant 2026.11 nebo novější. Nastavení integrace
a registry zařízení a entit zůstanou v konfiguraci Home Assistantu.

1. V Home Assistantu vytvoř úplnou zálohu. Pokud používáš novější verzi Tuya
   Local než tento balíček, použij balíček sestavený z odpovídající novější verze.
2. Rozbal ZIP mimo konfigurační složku HA. Odlož kopii aktuální složky
   `/config/custom_components/tuya_local` mimo `custom_components`.
3. Nahraď složku `/config/custom_components/tuya_local` složkou
   `custom_components/tuya_local` ze ZIPu. V HA ponech existující položky Tuya
   Local nastavené. Volba **Odinstalovat** v Marketplace by vyžadovala jejich odebrání.
4. Restartuj Home Assistant. Ověř, že stávající zařízení a entity jsou dostupné,
   a u elektroměru zkontroluj nové senzory.

Elektroměr, který už je nastavený jako eMylo EAI-90, používá dál stejný profil.
Profil přidává volitelné čítače energie fází a senzory napětí, proudu a příkonu
pro fáze B a C. Stávající čítač, senzory a relé používají původní identifikátory a
mapování. Fázové příkony přímo v Tuya Local ukazují 0 kW při vypnutém relé.
Po zapnutí čeká každý příkon na nový vzorek své fáze. Napětí, proud a čítače
energie dál vycházejí z původních údajů měřiče.

Případná aktualizace původní Tuya Local přes Marketplace nebo HACS může
tyto soubory přepsat. Pro návrat vrať uloženou původní složku na stejné místo
a restartuj Home Assistant.
