# Pilot 1: kodiranje dokumentacije, ChatGPT i Qwen (11.12.2026.)

Obim: 33 jedinice (3 sistema i 30 komponenti: Carbon, Primer, Fluent 2), snimak od 11.12.2026., kodbuk v1.5, uputstvo v1.0. Koderi: ChatGPT (Codex CLI 0.177.1, gpt-6.2-sol, medium) i Qwen (qwen3.6:35b, temperatura 0, seed 42, kontekst 32.768). Svi pokušaji su uspeli iz prvog puta, bez upozorenja. Najduži Qwenov ulaz je bio 18.730 tokena.

## 1. Rezultati (dijagnostika, ne konačna mera)

- Sirovo slaganje: 195 od 258 parova (75,6%). Komponente: Carbon 75/80, Primer 56/80, Fluent 2 51/80.
- Po stavkama (30 komponenti): B6 28, B1 26, B2 26, B3 26, B5 23, B8 21, B4 19, B7 13.
- Težinska kapa (kvadratna), 29 komponenti bez C-fluent2-10: B6 0,92; B1 0,61; B5 0,53; B3 0,36; B4 0,32; B7 0,22; B8 0,10; B2 0,00.
- B2 ima kapu 0,00 uz 26/30 slaganja, jer skoro sve ocene padaju na „2" (paradoks kape). U radu se uz kapu navodi i sirovo slaganje.
- Prag 0,70 prolazi samo B6. Konačna mera ide na četiri kodera, pa su ove brojke samo osnov za doradu kodbuka.
- Dokazi (doslovni navodi): ChatGPT 247 od 274 delova citata nalazi se u korpusu (90%), Qwen 257 od 335 (77%). Qwen češće prepričava iako uputstvo traži doslovan navod.

## 2. Odluka: komponenta koje nema u dokumentaciji sistema (C-fluent2-10)

ChatGPT je dao 0 na svih 8 stavki, uz napomenu da nula znači „nema dokaza u snimku". Qwen je primenio pravilo 8 i dao „nema komponente".

**Odluka: „nema komponente", izuzeto iz proseka.** Razlozi: (1) nula meri slabu dokumentaciju postojeće komponente, a ne odsustvo komponente, pa bi nule veštački spustile prosek sistema; (2) kodbuk već definiše pravilo 8; (3) zaključak se oslanja na proverljiv dokaz, spisak komponenata sistema u snimku (u korpusu je stranica „Web overview"). Isto pravilo važi za Polaris Tabs i druge slučajeve iz README_KORPUS.md. Broj takvih komponenti navodi se posebno, uz svaki sistem.

## 3. Uzroci neslaganja i predlog izmena kodbuka (v1.6, predlog)

Uzrok nije u koderima nego u definicijama stavki. Predlog važi za sva četiri kodera.

**B7 (tokeni i stilovi), 13/30.** ChatGPT računa i zahteve o kontrastu i minimalnoj veličini (npr. „kontrast 3:1", „cilj 24×24 px"), Qwen samo eksplicitna pravila o bojama, razmacima i tipografiji. Predlog: B7 broji samo pravila o vizuelnim svojstvima (boja, razmak ili veličina, tipografija) i navođenje tokena. Zahtevi o kontrastu i ciljnoj veličini pripadaju B3 i ne broje se u B7. 0 = nema; 1 = opšta pravila (npr. „sentence case", „kompaktan raspored smanjuje padding"); 2 = vrednosti ili tokeni po stanju ili kontekstu (npr. tabela tokena po stanjima).

**B8 (namena i odnos prema drugim komponentama), 21/30.** Oba kodera citiraju isti tip rečenice („Do not use…"), ali ChatGPT daje 2 za prosto pravilo, a Qwen traži upućivanje na drugu komponentu. Predlog: 1 = opisana je namena; 2 = opisana je namena i navedeno je kada se komponenta ne koristi ili koja se druga komponenta koristi umesto nje.

**B4 (kod i implementacija), 19/30.** Qwen računa spisak okvira i veze ka spoljnom Storybook-u kao „više okvira" (2), ChatGPT računa samo kod ili uputstvo koji se zaista nalaze u tekstu. Predlog: kodira se samo ono što je u tekstu jedinice. 0 = nema; 1 = uputstvo ili kod za jedan okvir, ili samo veza ka spoljnom kodu ili Storybook-u; 2 = kod ili uputstvo u tekstu za najmanje dva okvira ili samostalan primer. Ograničenje (Carbon „/code" stranice i Fluent 2 nemaju kod u snimku) navodi se u radu.

**Uputstvo v1.1 (jedna rečenica u tački 4):** „Ako komponenta ne postoji u spisku komponenti sistema u priloženom tekstu, svih 8 stavki je 'nema komponente'; vrednost 0 se daje samo kada komponenta postoji, a dokumentacija stavku ne sadrži." Uputstvo dodatno poziva na „doslovan navod": u v1.1 dodati „ne prepričavaj i ne sažimaj; ako nema doslovnog navoda, upiši 'nema'".

## 4. Šta dalje

1. Odobriti izmene iz odeljka 3 (kodbuk v1.6, uputstvo v1.1). Ove izmene primenjuju se i za ljudske kodere.
2. Potvrdu izmena raditi na jedinicama koje nisu u ovom pilotu (GOV.UK i Polaris, 20 komponenti), da se ne meri na istim primerima na kojima su definicije popravljane.
3. Pre glavnog kodiranja: commit i tag protokola (kodbuk, uputstvo, šema, korpus, SHA-256).
4. U rad (2.1.2 i Prilog 3): verzija uputstva i kodbuka, datum snimka 11.12.2026., podešavanja kodera, ovaj pilot kao opis kako je kodbuk doteran.

## 5. Ograničenja ovog pilota

- Samo dva AI kodera, bez ljudskih. Slaganje dva modela nije mera tačnosti.
- Pilot je rađen na istom korpusu na kojem će se kodirati; zato se konačna procena slaganja ne računa iz ovih jedinica.
- Provera doslovnosti navoda radi nad tekstom bez razmaka i velikih slova; navodi iz tabela mogu biti označeni kao „nema" zbog razlike u formatu (konzervativna provera).
