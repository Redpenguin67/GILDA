<div align="center">

<img src="assets/logo.png" width="160" alt="GILDA">

# GILDA

![Versione](https://img.shields.io/badge/versione-4.1.1-c0392b) ![Sistemi](https://img.shields.io/badge/Linux_·_Windows-0078d4) ![Licenza](https://img.shields.io/badge/Licenza-MIT-blue)

[![Scarica il .deb](https://img.shields.io/badge/⬇_Scarica-rp--gilda__4.1.1__all.deb-c0392b?style=for-the-badge&logo=debian&logoColor=white)](https://github.com/Redpenguin67/GILDA/releases/download/v4.1.1/rp-gilda_4.1.1_all.deb)

</div>

---

## 🎯 A cosa serve

**Gestione Integrata dei Livelli glicemici, del Dosaggio insulinico e di supporto all'Alimentazione.**

## ✨ Che cosa fa

- 📸 **Pasto dalle foto:** fino a 5 foto e/o una descrizione; l'AI (Gemini, poi Groq) riconosce alimenti e grammi e stima carboidrati, grassi, proteine e calorie.
- 💉 **Proposta di insulina:** dose calcolata dal piano terapeutico (rapporto insulina:carboidrati, ISF, target), arrotondata alla mezza unità, che si ricalcola dal vivo correggendo grammi, quanto si è mangiato e glicemia.
- 🥫 **Database alimenti:** tabella di base, alimenti tuoi e importati da Excel o CSV; «Chiedi all'AI» per quelli che mancano.
- 📒 **Diario:** pasti, unità fatte, glicemia dopo il pasto e note, per periodo.
- 🩸 **Analisi e visite:** valori delle analisi del sangue, visite con la prossima data e il referto allegato (PDF o foto).
- 📄 **Report PDF:** scheda, piano, riepilogo, grafici, diario, analisi e visite, pronti per il diabetologo.
- 📱 **GILDA Mobile:** un file HTML per il browser del telefono, per calcolare il pasto fuori casa; con «Condividi» il pasto arriva nel diario del computer.
- 🔍 **Testo grande:** A / A+ / A++, pulsanti grandi, primo avvio guidato, pensato anche per chi ha qualche anno in più.
- 💾 **I dati restano tuoi:** database sul computer, copia automatica e ripristino, nessun server.

## Cosa serve

- **Linux:** Debian 13, LMDE 7 o derivate; le librerie (PyQt6, SQLAlchemy, requests, openpyxl) le installa apt.
- **Windows:** 10 o 11, niente da installare a parte: il setup contiene già tutto.
- **Telefono:** un browser moderno (Chrome su Android) per GILDA Mobile.
- Una chiave **Gemini** e/o **Groq** per l'analisi con l'AI (si inserisce nel programma, oppure si usa quella di IGLOO se c'è); senza chiavi resta il calcolo dal database alimenti.

## Installazione

**Linux**

```bash
sudo apt install ./rp-gilda_*_all.deb
rp-gilda          # oppure dal menu: Red Penguin Software → GILDA
```

**Windows:** avvia il setup scaricato dalla Release; GILDA compare nel menu Start, cartella *Red Penguin Software*. Il setup non è firmato digitalmente: prima di avviarlo confronta l'impronta SHA-256 con quella della Release.

**Telefono:** copia il file di GILDA Mobile sul telefono (cavo, cloud personale o mail a te stesso) e aprilo nel browser.

## Uso lecito

GILDA è un programma personale di supporto e **non è un dispositivo medico**: la dose proposta è solo indicativa e la decisione finale spetta sempre al paziente e al medico. Le stime dell'AI possono sbagliare: controlla sempre grammi e carboidrati. Il software è fornito così com'è, senza garanzie; l'autore declina ogni responsabilità per un uso non corretto.

## ⬇️ Scarica

Versione **4.1.1** · 🐧 Linux · 🪟 Windows (setup.exe)

| File | Che cos'è |
|---|---|
| [`rp-gilda_4.1.1_all.deb`](https://github.com/Redpenguin67/GILDA/releases/download/v4.1.1/rp-gilda_4.1.1_all.deb) | 📦 Pacchetto per Linux |
| [`GILDA-4.1.1-setup.exe`](https://github.com/Redpenguin67/GILDA/releases/download/v4.1.1/GILDA-4.1.1-setup.exe) | 🪟 Setup per Windows |
| [`GILDA_mobile_v4.1.1.html`](https://github.com/Redpenguin67/GILDA/releases/download/v4.1.1/GILDA_mobile_v4.1.1.html) | 📱 App per il telefono (si apre nel browser) |
| [`GILDA_v4.1.1_Scheda.pdf`](https://github.com/Redpenguin67/GILDA/releases/download/v4.1.1/GILDA_v4.1.1_Scheda.pdf) | 📄 Scheda |
| [`GILDA_v4.1.1_Manuale_Operativo.pdf`](https://github.com/Redpenguin67/GILDA/releases/download/v4.1.1/GILDA_v4.1.1_Manuale_Operativo.pdf) | 📘 Manuale operativo |
| [`GILDA_Credits.pdf`](https://github.com/Redpenguin67/GILDA/releases/download/v4.1.1/GILDA_Credits.pdf) | 🏷️ Credits |

Tutti i file sono anche nella [Release v4.1.1](https://github.com/Redpenguin67/GILDA/releases/tag/v4.1.1); la versione precedente è fra le [Release](https://github.com/Redpenguin67/GILDA/releases).

## 🚀 Installazione su Linux

Scarica i file nella stessa cartella, apri un terminale lì e installa:
```bash
sudo apt install ./rp-gilda_4.1.1_all.deb
```
Lo trovi nel menu principale, categoria **Red Penguin Software**, o con il comando `rp-gilda`. Si installa sopra la versione precedente: i parametri restano. I documenti sono anche in `/usr/share/doc/rp-gilda/`.

Se la cartella è nella tua home, alla fine apt può scrivere «Lo scaricamento è eseguito come root, ma non in una sandbox…»: è solo un avviso, l'installazione è completa.

## 🪟 Windows

Scarica [`GILDA-4.1.1-setup.exe`](https://github.com/Redpenguin67/GILDA/releases/download/v4.1.1/GILDA-4.1.1-setup.exe) e avvialo: installa il programma con il suo menu Start; si disinstalla dal Pannello di controllo. Provato su Windows 11.

> [!IMPORTANT]
> **Avviso dell'antivirus.** Alcuni motori antivirus possono segnalare il `setup.exe` o il programma installato
> come sospetti. Sono **falsi positivi**: una reazione frequente ai programmi Python trasformati in eseguibile e
> **non firmati digitalmente**. Confronta l'impronta SHA-256 qui sotto e guarda il referto pubblico di VirusTotal.

| File | SHA-256 | VirusTotal |
|---|---|---|
| `GILDA-4.1.1-setup.exe` | `24aa30f1a12743e53f24915eadd58eee4cae623de08110064b83df77770762ff` | [Referto](https://www.virustotal.com/gui/file/24aa30f1a12743e53f24915eadd58eee4cae623de08110064b83df77770762ff) |

- **PowerShell:** `Get-FileHash .\GILDA-4.1.1-setup.exe -Algorithm SHA256`
- Al primo avvio Windows può mostrare *«Windows ha protetto il PC»* (SmartScreen) perché il file non è firmato: verificata l'impronta, scegli **Ulteriori informazioni → Esegui comunque**.

## 🔎 Impronte SHA-256

```
e97dccc5b1f7b560ea77e5fadfd8c911cffeb5c675ee5f0fd2acd7aaa0ed5b60  rp-gilda_4.1.1_all.deb
24aa30f1a12743e53f24915eadd58eee4cae623de08110064b83df77770762ff  GILDA-4.1.1-setup.exe
f293ced099b147e2cf0af4889575b8e777b75096a32e8106c4df6702236bf8a8  GILDA_mobile_v4.1.1.html
```
Su Linux: `sha256sum <nome del file>`. Ogni nuova versione ha impronte diverse: confronta sempre con questa pagina.

## ⚖️ Uso lecito

> [!WARNING]
> Usa questo programma solo su sistemi, reti e dati di cui sei responsabile o per cui hai un'autorizzazione scritta. L'autore declina ogni responsabilità per un uso non corretto o illegale del software.

---

<div align="center">

⬅️ **[Torna a Red Penguin Software](https://redpenguin67.github.io/)**

<sub>Powered by Red-Penguin 🐧 · licenza MIT · <a href="mailto:IamRedPenguin@proton.me">IamRedPenguin@proton.me</a></sub>

</div>
