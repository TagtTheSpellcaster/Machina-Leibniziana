# Machina Leibniziana

Emulatore didattico della **calcolatrice di Leibniz** (*Stepped Reckoner*) e delle macchine che ne derivano, in un unico file HTML autosufficiente.
Parte della serie **OFFICINA DEGLI ENIGMI** – Machina N° 018 – VERSIONE 1.0.

Storia, meccanismo interno animato, uso pratico, esercizi e uso libero.

[Puoi usarlo qui](https://tagtthespellcaster.github.io/Machina-Leibniziana/)

## Contenuto

| Scheda | Descrizione |
|---|---|
| Storia | Cronologia, la macchina in breve, fonti (con date discordanti segnalate come tali) |
| Dentro la macchina | Il tamburo a gradini, moltiplicare, dividere, il riporto, la ruota a pioli; animazioni con modalità passo-passo |
| Come si usa | Tutorial guidato |
| Esercizi | 15 esercizi con suggerimento e soluzione animata |
| Laboratorio | Uso libero, con due versioni della macchina (a quadrante / aritmometro a sola manovella) e «calcolo guidato» (moltiplicazione, divisione, somma, sottrazione) |
| Discendenti | Aritmometro, ruota a pioli (Odhner), Curta e confronto fra i modelli |

## Modello della macchina

- Operando a 8 cifre, risultato a 16 cifre, contatore a 8 cifre, carrello con 9 posizioni.
- Tamburo a gradini con 10 settori (0 liscio, 1–9 con cresta di lunghezza pari al numero); il pignone avanza di *d* denti a ogni giro.
- Moltiplicazione per somme ripetute con spostamenti del carrello, divisione per sottrazioni ripetute; riporto e prestito propagati in sequenza.
- I risultati negativi sono mostrati in complemento.

Scelte dell'emulatore, non fatti storici accertati: il contatore è rappresentato con una finestra dedicata ed è configurabile per contare somme o sottrazioni. La natura esatta del difetto del riporto dell'originale non è descritta, perché le fonti consultate non la specificano.

## Uso

Aprire `machina-leibniziana.html` in un browser moderno. Non servono server, rete o installazioni: font, stili e script sono incorporati nel file, che può essere letto e modificato con un normale editor di testo. Può anche essere pubblicato così com'è, per esempio con GitHub Pages.

## Note sui contenuti

I testi storici sono sintesi da fonti secondarie elencate nella scheda «Storia» (tra cui Wikipedia, voci *Stepped reckoner*, *Arithmometer*, *Pinwheel calculator*). Dove le fonti si contraddicono su date o attribuzioni, il testo lo indica. Chi riutilizza i contenuti dovrebbe verificarli sulle fonti primarie.

## Licenza

Copyright © Alessandro Valli.

Questo programma è software libero: è distribuito secondo i termini della **GNU Affero General Public License, versione 3 o successiva** (AGPL-3.0-or-later). Chi lo modifica e lo rende disponibile agli utenti tramite una rete deve offrire loro anche i sorgenti modificati. Il testo completo è nel file `LICENSE` e su <https://www.gnu.org/licenses/agpl-3.0.html>.

Il programma è distribuito senza alcuna garanzia.

### Componenti di terzi

I font **Cinzel** e **Cormorant Garamond**, incorporati nel file, sono distribuiti con licenza SIL Open Font License 1.1 (pacchetti `@fontsource/cinzel` e `@fontsource/cormorant-garamond`).
