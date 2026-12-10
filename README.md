# Forenzička analiza mrežnog saobraćaja

Završni rad prvog ciklusa studija, Elektrotehnički fakultet Univerziteta u Sarajevu, Odsjek za računarstvo i informatiku, septembar 2026.

**Autorica:** Emina Hadžić  
**Mentor:** Red. prof. dr. Saša Mrdović

📄 **[Pročitaj rad (PDF)](Zavrsni_rad_Emina_Hadzic.pdf)**

## O radu

Rad prikazuje postupak forenzičke analize mrežnog saobraćaja i prepoznavanja indikatora kompromitacije (IoC). Teorijski dio obuhvata digitalne i mrežno-zasnovane dokaze, OSCAR metodologiju forenzičke istrage i osnovne mrežne protokole (TCP/UDP, DNS, HTTP, TLS, OCSP).

U praktičnom dijelu analiziran je snimak saobraćaja računara zaraženog malverom **Lumma Stealer** ([izvor](https://www.malware-traffic-analysis.net/2026/01/31/page2.html)):

1. **Statistička analiza:** izdvojen host s neuobičajeno velikim obimom saobraćaja
2. **DNS analiza:** ponovljeni upiti prema sumnjivoj domeni `whitepepper.su`
3. **Provjera reputacije:** domena označena kao zlonamjerna kod 22 od 92 vendora na VirusTotal-u
4. **HTTP analiza:** POST zahtjevi s fingerprinting podacima o sistemu na `/api/set_agent` i lažno predstavljanje kao različiti preglednici uz isti identifikator sesije
5. **TCP/TLS analiza:** kontinuirana komunikacija s Command & Control serverom

Radi poređenja analiziran je i legitimni saobraćaj vlastitog računara.

**Zaključak:** kompromitovani sistem se ne prepoznaje po jednom tehničkom detalju, nego po obrascu koji povezuje više nezavisnih indikatora.

## Alati

Wireshark · VirusTotal

## Ključne riječi

mrežna forenzika · analiza mrežnog saobraćaja · Wireshark · VirusTotal · Command & Control · Lumma Stealer
