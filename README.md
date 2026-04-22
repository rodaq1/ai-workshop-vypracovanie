## 1. CLI vs GUI

Mnoho AI asistentov funguje ako **CLI** nástroj.

**CLI** znamená Command Line Interface a znamená to, že s nástrojom komunikujeme cez textové príkazy.

**GUI** znamená Graphical User Interface - klasické okná, tlačidlá, myš.

### Výhody CLI pre programátorov

Doplň výhody:
- Rýchlejšie pre skúsených používateľov
- Ľahko sa skriptuje (automatizácia)
- Funguje cez vzdialený prístup (SSH)
- Menej náročné na výkon a pamäť

---

### Kedy začať novú session?

Napíš 2 dôvody, prečo by si chcel začať novú session:

1. Preplnenie kontextového okna, model začne zabúdať na komunikáciu, ktorá bola na začiatku.

2. Nový task, ktorý nesúvisí z predchádzajúcim.

---

### Prečo existujú lokálne nastavenia?

Lokálne nastavenia typicky **nie sú** súčasťou Git repozitára.

Je to preto, lebo: obsahujú citlivé údaje (ako API kľúče) alebo špecifické preferencie,premenné

---

### Compaction (komprimácia)

Keď konverzácia presiahne limit, AI asistent vykoná **compaction**:

**Compaction** = sumarizácia,súhrn staršej časti konverzácie do kratšieho textu

**Výhoda:** AI môže pokračovať v práci

**Nevýhoda:** strata presnosti,kontextu (niektoré detaily sa stratia)

---

### Prečo ich používať?

Ľahšie sa kontrolujú zmeny pred ich akceptovaním.

---

### Auto-accept módy

**Čo typicky môže AI robiť bez pýtania:**
- Čítať súbory
- Editovať súbory v projekte

**Čo stále vyžaduje povolenie:**
- Git operácie (push, reset)
- spúšťanie shell príkazov
- Operácie mimo projekt

---

## 7. Dangerous Mode

Niektorí asistenti ponúkajú režim, ktorý preskočí všetky povolenia.

**Riziká:**
- AI môže prepísať/poškodiť git históriu
- AI môže vymazať súbory
- AI môže spustiť nebezpečné skripty

---

### Kedy by sa to mohlo hodiť?

Pri použití v kombinácii so izolovaným prostredím.

---

Predstav si sandbox ako: izolované digitálne pracovisko respektíve prostredie, ktoré je oddelené od ostatných procesoch v operačnom systéme

---

# ČASŤ 4: Version Control a Undo

## 9. Vracanie zmien

### Prečo je Git dôležitý pri práci s AI?

1. umožňuje bezpečné experimentovanie

2. pri nefunkčnom kóde sa vieme dostať k starším verziam repozitára

---

### Dôležité

Pred väčšími zmenami je **VŽDY** dobré urobiť commit alebo zálohu.

---


## ČASŤ 5: Plan Mode

### Kedy použiť Plan Mode?

- Pri komplexných úlohách
- Keď si nie som istý výsledkom
- Pri úlohách ovplyvňujúcich viacero súborov

### Výhody

1. Predídeš zbytočným chybám
2. Môžeš ovplyvniť riešenie skôr než je implementované
3. AI lepšie pochopí tvoje požiadavky

---

# ČASŤ 6: Context Engineering a projektové inštrukcie

### Stratégia použitia

V inštrukciách môžeš napísať:
```
Keď implementuješ novú funkcionalitu, pozri sa do @SPEC.md
```

**Prečo je to lepšie?** AI má k dispozícii detailnú technickú dokumentáciu, čím sa znižuje riziko halucinácií pri implementácii novej funkcionality.

---

## 12. Projektové inštrukcie (CLAUDE.md)

### Kedy sa načíta?

Tento súbor sa **automaticky načíta** pri každej session a stáva sa súčasťou systémového promptu.
Prečo má byť stručný? Aby zbytočne neplytval drahocenným miestom v context window (tokenmi)

---

## 13. Context Engineering

**Context Engineering** = umenie poskytnúť AI správny kontext.

### Základné princípy

| Princíp | Vysvetlenie |
|---------|-------------|
| Relevantnosť | Pridávaj len potrebné informácie |
| Stručnosť | Šetri tokeny |
| Štruktúra | Používaj formátovanie pre lepšiu čitateľnosť |

### XML tagy pre štruktúru

```xml
<error>
TypeError: Cannot read property 'map' of undefined
    at UserList.js:15
</error>
```

**Prečo je to lepšie?** AI dokáže presne odlíšiť štruktúrované dáta (napr. chybu) od tvojich inštrukcií.

---

### Výhody a nevýhody

| Výhody | Nevýhody |
|--------|----------|
| Vidíš ako AI uvažuje | Spotrebuje viac tokenov |
| Kvalitnejšie odpovede | pomalšia odpoveď |
| Odhalíš chyby v uvažovaní | |

### Kedy ho vypnúť?

Pri jednoduchých úlohách, kde nepotrebujeme detailné uvažovanie.

---

### Tip: Markdown dokumentácia

Väčšina dokumentácií ponúka Markdown verziu. Je lepšia, pretože:
- Menej "šumu"
- Šetrí tokeny
- Lepšie sa vyhodnocuje,spracováva

---

## 17. MCP - Model Context Protocol

**MCP** = štandard pre pridávanie nových nástrojov a zdrojov pre AI asistentov.

Príklad: MCP server pre dokumentáciu umožňuje AI ľahšie vyhľadávať v externých znalostných zdrojoch.

---


## ČASŤ 8: Skills a Custom Commands

### Third-party skills

Existujú platformy so zdieľanými skills (napr. skills.sh).

**Výhoda používania hotových skills:** Nemusím manuálne písať zložité inštrukcie, získaš overené a vyladené workflow pre špecifickú úlohu.

---

### Príklad použitia

Po každej úprave súboru automaticky spustiť formátovač kódu.

**Hook sa spustí po:** úspešnom uložení/úprave súboru

**Vykoná:** automatický linting alebo formátovanie kódu

---

### Prečo je to dôležité?

AI môže robiť chyby. Feedback loop jej umožňuje:
1. Vykonať zmenu
2. otestovať výsledok
3. Opraviť chyby
4. Opakovať

### Typy feedback loops

| Typ | Popis |
|-----|-------|
| Unit testy | AI spustí testy a opraví zlyhania |
| Browser testing | AI otvorí prehliadač a skontroluje UI |
| Linting | AI skontroluje kvalitu kódu |

### Príklad: Playwright

Playwright umožňuje AI otvoriť prehliadač a otestovať webstránku.

**Nevýhoda feedback loops:** Vyššia spotreba tokenov a času

### Pozor na testy písané AI

AI má tendenciu písať testy, ktoré vždy prejdú.

Preto je dobré testy buď písať pred implementáciou alebo ich dôkladne manuálne skontrolovyť.

---

## 23. Multi-Agent systémy (Ralph Loops)

**Multi-Agent systém** = viacero AI agentov pracujúcich spoločne alebo AI bežiaca v slučke.

### Ralph Loop - koncept

```
+-----------------------------------------------------------+
|                      RALPH LOOP                           |
|                                                           |
|  while (tasks_remaining && iterations < MAX):             |
|      1. Agent si vyberie task zo zoznamu                  |
|      2. Implementuje riešenie                             |
|      3. Spustí testy                                      |
|      4. Označí task ako hotový                            |
|      5. Pokračuje na ďalší task                           |
|                                                           |
+-----------------------------------------------------------+
```

### Ako to funguje?

1. Vytvoríš zoznam úloh (napr. v PRD súbore)
2. Spustíš agenta v slučke
3. Agent si vyberá a plní úlohy automaticky
4. Ty len kontroluješ výsledky

### Výhody

- Menej manuálnej práce
- Vhodné pre demo verzie

### Nevýhody

- Menšia kontrola nad procesom
- Agent sa môže "zaseknúť"
- Stále potrebuješ dobrý plán a jasné úlohy

### Čo je potrebné pre úspešný Ralph Loop?

1. Dobre definované úlohy
2. Funkčné testy
3. Sandbox prostredie pre kontext projektu
4. Kvalitný project knowledge

---

### 22. Feedback Loops
Mechanizmus, kde AI sama overuje svoju prácu.
* Cieľ: Overiť a otestovať výsledok.
* Príklad: Playwright umožňuje AI otvoriť prehliadač a nasimulovať správanie používateľa na webstránke.
* Nevýhoda: Vyššia spotreba tokenov a času.
* Pozor: AI má tendenciu písať testy, ktoré vždy prejdú (falošne pozitívne), preto ich treba manuálne kontrolovať.
