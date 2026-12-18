# BoxFlow LMS/TMS – Prototyp (Ú6)

Spustitelný klientský prototyp pro ověření TO-BE procesu zpracování nevyzvednuté zásilky z výdejního boxu včetně DMN tabulky `UrcitZpusobVyporadaniExpirace`.

- **GitHub Pages:** https://kubakucera.github.io/omo1-prototyp-u6/
- **Autor:** Jakub Kučera

## Spuštění

Prototyp je řešen jako jedno-souborová webová aplikace (`index.html`, Tailwind CSS + JavaScript) bez nutnosti instalace backendu nebo databáze:

1. Otevřete přímo odkaz na GitHub Pages, nebo
2. stáhněte repozitář a otevřete `index.html` v běžném webovém prohlížeči.

## Co prototyp pokrývá

- **Příjemce (UC-01):** výzva po expiraci (`MF_1`), rozhodovací formulář (`form_decision`, `MF_2`), 24h timeout (`Catch_IS_Timeout`, `BoundaryEvent_User_Queued`), potvrzení (`MF_3`, `MF_7`, `MF_8`) a validace chyb `401 -> 409 -> 422`.
- **LMS & TMS / DMN Engine:** uložení zásilky, 48h expirace a návrat časovače při prodloužení, uzamčení/obnovení PINu, simulace výpadku REST webhooku s hodinovým dávkovým fallbackem, všech 5 pravidel DMN tabulky a kontrola PINu / jednorázového kurýrního kódu.
- **Operátor logistiky (UC-02, UC-04):** přehled expirací, výpočet kapacity trasy, vydání kurýrního kódu po naplánování trasy, řešení nedostatku kapacity (`VEH-01` / `VEH-02` / `cancelled`) a řešení reklamací (`MF_6`).
- **Kurýr (UC-02):** převzetí úkolu, ověření kapacity u boxu, vyjmutí a sken odběru nebo odložení na další den (`Catch_Cour_NextDay`).
- **Pracovník depa (UC-03):** individuální sken a kontrola stavu, větvení při poškození (`claim_open`) nebo přes `GW_Depot_NextStep` na `redelivery` (`MF_4`) či `returned` (`MF_5`).
- **BI a audit:** přehled metrik včetně průměrné doby blokace PINu, výpis atributů entity `Parcel`, auditní log a export do `.csv` / `.txt`.

## Rychlé scénáře k ověření

V záložce **DMN & Scénáře ověření** lze jedním kliknutím spustit připravené scénáře:
- prodloužení úložní doby (`extensionCount = 0` -> pravidlo 1, nový PIN, reset 48h časovače),
- limit prodloužení `>= 2` (pravidlo 2 -> `pending_pickup`, `MF_8`),
- timeout 24 h (pravidlo 4 -> `pending_pickup`, `MF_7`),
- pořadí HTTP chyb `401 -> 409 -> 422`,
- nedostatečná kapacita vozu,
- poškození zásilky na depu a vyřízení reklamace,
- výpadek webhooku a hodinový dávkový fallback.

## Omezení prototypu

- Časové lhůty (48 h, 24 h, denní odklad) se spouštějí ručními akcemi v rozhraní.
- Síťová komunikace, autentizace, bezpečnostní požadavky, SLA metriky i zátěžové testy jsou simulovány lokálně v prohlížeči.
- BI report se exportuje do `.csv` a `.txt` (nikoli do nativního `.pdf`).
