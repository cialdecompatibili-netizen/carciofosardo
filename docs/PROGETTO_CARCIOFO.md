# PROGETTO CARCIOFO SARDO - Carciofo Spinoso Sardo (8/11/2026)

Sito shop (Jekyll, clone di mistraltemplate1, IT+EN). Tema: **Carciofo Spinoso di Sardegna** - coltivarlo, lavorarlo, venderlo online.
Questo file sta in `docs/` (non viene pubblicato). Regole del template: `CLAUDE.md`, `docs/CLONAZIONE.md`.

## 1) Ricerca di mercato (web, 8/11/2026)
- Il carciofino sott'olio e' tra le conserve vegetali piu' richieste e vendute; crescono i prodotti da varieta' tipiche: https://www.gamberorosso.it/notizie/classifiche/28-carciofini-sottolio-migliori-classifica
- Prezzi di confronto: bio 120 g 6,80 EUR (https://www.macrolibrarsi.it/prodotti/__carciofini-sott-olio-bio.php); cuor di carciofini 200 g 8,50 EUR (classifica Gambero Rosso); crema 190 g 7,90 EUR (e-circles.org); semi di carciofo bustina 3,52 EUR (macrolibrarsi.it).
- Spicchi in olio con DOP citata in etichetta esistono: https://www.gamberorosso.it/prodotti/conserve-confetture/carciofo-spinoso-di-sardegna-dop-in-olio-evo-di-sardegna-dop/
- Coltivazione: si moltiplica con carducci e ovoli; semina febbraio-maggio (https://www.cosedicasa.com/casa-in-fiore/piante/carciofo-pianta-64598). Spinoso = invernale, vendita fresco da meta'-fine novembre.
- Uso: crudo con olio di Sardegna, alla brace, fritto, sott'olio (https://www.dissapore.com/spesa/carciofo-spinoso-di-sardegna/).
- DOP: confezione chiusa con logo e numero di serie (https://artsandculture.google.com/exhibit/gQc8641e). Altre DOP sarde per la dispensa: olio EVO, zafferano, Fiore Sardo, Pecorino Sardo.

## 2) Categorie (id | IT | EN)
freschi | Freschi | Fresh
sottolio | Sott'olio e conserve | Preserves in oil
creme | Creme, patè e condimenti | Creams, pâtés and sauces
essiccati | Essiccati e snack | Dried and snacks
tisane | Tisane e benessere | Herbal teas and wellness
liquori | Liquori e bevande | Liqueurs and drinks
semi | Semi, piante e orto | Seeds, plants and garden
libri | Libri e guide | Books and guides
box | Box regalo | Gift boxes
(Fase 2: Dispensa sarda = prodotti di altri produttori sardi, prezzi da concordare coi fornitori.)

## 3) Listino (prezzi PROPOSTI in EUR, da confermare coi costi)
**Freschi** (nov-mag, spedizione refrigerata): fresco-box-6 Capolini box da 6 = 10,50 | fresco-box-12 box da 12 = 19 | fresco-cassetta-24 cassetta da 24 = 36 | fresco-gambo-lungo-6 gambo lungo box da 6 = 12,50 | punta-10 carciofi di punta (capu principale) box da 10 = 14 | puliti-400 puliti pronti 400 g = 7
**Sott'olio**: spicchi-olio-190 = 9 | cuori-olio-280 = 12 | interi-olio-280 = 10 | spicchi-aglio-menta-190 = 9 | al-naturale-280 = 6,50 | grigliati-190 = 10 | mignon-70 = 14
**Creme**: crema-190 = 8,50 | pate-peperoncino-140 = 7,50 | pesto-mandorle-130 = 8 | carciofata-280 = 9 | sugo-300 = 6,50 | crema-bottarga-90 = 10
**Essiccati**: chips-40 = 4,50 | fette-essiccate-50 = 7 | polvere-50 = 6 | pasta-500 = 4,90
**Tisane**: tisana-20 (20 filtri) = 6 | foglie-essiccate-50 = 5 | estratto-50ml = 10,50
**Liquori**: amaro-50cl = 19 | liquore-50cl = 17,50 | sciroppo-25cl = 9,50 (alcolici: solo maggiorenni, regole fiscali a parte)
**Semi e piante**: semi-bustina (20 semi) = 3,90 | carducci-5 (autunno) = 14 | piantina-vaso = 5 | kit-coltiva = 21 | capolino-secco-3 = 7
**Libri (digitali)**: guida-coltivazione = 8,50 | ricettario = 6,50 | guida-conservare = 4,90
**Box**: box-assaggio = 24 | box-cucina = 35 | box-natale = 54

## 4) Note legali e di prodotto (da verificare prima di vendere davvero)
- DOP: chiedere al Consorzio di tutela cosa si puo' scrivere in etichetta; nei testi del sito NON si dichiara DOP.
- Sott'olio e creme: laboratorio autorizzato, HACCP, pastorizzazione sicura (botulino). Senza laboratorio: freschi, semi, guide, box; conserve in conto terzi.
- Tisane: niente promesse di salute in etichetta, solo uso tradizionale.
- Semi e piante vive: registrazione al servizio fitosanitario / passaporto delle piante. I semi NON danno piante identiche alla madre (lo spinoso si moltiplica con carducci): scriverlo in scheda.
- Prezzi e formati sono SEGNAPOSTO (regola del template): nei testi solo cose generiche, nessun dato tecnico inventato.

## 5) Foto
- Motore: `C:\Users\mirco\Desktop\gemini_auto` (guida: `CLAUDE.md`, `IMMAGINI_API.md`). Comando universale: `core\prodotto.py`; foto dei soli prodotti senza immagine: `core\foto_sito.py --repo <repo> --api --ids a,b`.
- Prompt in `_data/foto_prompt.json` (template senza testo, sfondo chiaro) + aspetto per ogni id. Sito multilingua: foto SENZA testo.
- Costo ~22 crediti a foto, finestra 5 h = 600 crediti = ~27 foto. Un solo generatore alla volta. Controllo: `python img.py --crediti`.
- Foto gratis in rete (piano B): solo con licenza libera (Wikimedia Commons CC0/CC-BY, Unsplash, Pexels), citando la fonte se richiesto.

## 6) Piano di sviluppo / stato
- [x] Ricerca e listino (8/11)
- [x] Questo file
- [ ] Categorie IT+EN, menu, blocco catalogo in home
- [ ] 40 prodotti nel catalogo con pagine IT+EN (senza foto)
- [ ] Foto: prima ondata (prodotti principali di ogni categoria)
- [ ] Foto: resto del catalogo (a ogni reset dei crediti)
- [ ] Togliere segnaposto (4 prodotti nascosti, categoria secchi/dried)
- [ ] Contact endpoint del cliente (ora punta a un worker di un altro sito), autore/bio, WhatsApp
- [ ] Controllo `automation\controllo.ps1` e verifica online
- [ ] Fase 2: Dispensa sarda, ordini reali (ordini.tracker), blog con articoli
