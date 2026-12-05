# Přihláška do programu Grok for Builders — podklady (CZ)

## (A) Kdo jsem

Jsem Ladislav, ajťák s původním zázemím v měření a regulaci. Ve volném čase jsem radioamatér a bastlíř — rád věci propojuji a dotahuji do stavu, kdy opravdu běží. Stavím si osobní „kancelář botů“ postavenou na Grokovi, která mi pomáhá s prací i s chodem domácnosti. Nejsem firma, je to vlastní projekt, který denně používám.

## (B) Co stavím s Grokem

Stavím kancelář AI botů, ve které je Grok hlavní asistentkou a koordinátorkou. Asistentka Klára (Grok Bot) se mnou mluví česky, drží kontext, rozděluje práci specializovaným botům a kontroluje jejich výsledky. Vše je vidět na dashboardu kanceláře na Raspberry Pi a boti jsou napojeni na Home Assistant, takže hlídají i domácnost.

- **Klára (Grok)** — hlavní asistentka: komunikace se mnou, plánování, zadávání a kontrola práce.
- **Specializovaní boti** — Marek (pracovní věci: kalendář, úkoly), Lucie (pošta a Messenger: třídění, koncepty odpovědí, upozornění), Ondra (novinky: denní přehledy, sledování zdrojů).
- **Programátor** — T3 Code na pracovním PC (Claude a Codex). Klára mu zadává úlohy v pevném formátu CÍL / SMÍŠ SAHAT / HOTOVO ZNAMENÁ, programátor si výsledek sám ověří a zapíše poučení. Volí se nejlevnější model, který úlohu zvládne, a sleduje se spotřeba limitů.
- **Dashboard kanceláře** — webová stránka v čistém SVG + CSS + JS bez knihoven: izometrická kancelář, kde se postavy botů pohybují podle toho, co právě dělají (počítač, kalendář na stěně, nástěnka s poznatky). Běží v kiosku na displeji s Raspberry Pi; statusy chodí jako jednoduché push zprávy (bot, status, krok).
- **Home Assistant** — boti čtou stavy domácnosti (elektřina, kotel, přítomnost, kamery), posílají upozornění a hlásí anomálie; kotelní alarm sleduje trend teplot a ozve se dřív, než nastane problém. Hlasová upozornění (TTS) jdou přes Raspberry Pi.
- **Lokální malé modely** (Qwen, Granite přes llama.cpp) — na neurgentní levnou práci, např. třídění pošty.

Co zatím nefunguje dokonale: je to projekt jedné domácnosti, ne hotový produkt; dashboard zobrazuje jen to, co boti sami nahlásí; lokální modely nasazuji jen tam, kde nevadí pomalejší a méně přesná odpověď. Čísla o provozu zatím nemám zpracovaná, proto je neuvádím.

## (C) K čemu Grok používám

- Jako hlavního asistenta a orchestrátora celé kanceláře botů.
- Na každodenní komunikaci v češtině — dotazy, rozhodování, rychlé shrnutí.
- Na plánování a denní přehledy (práce, kalendář, novinky).
- Na kontrolu výsledků práce programátorských agentů — Klára zadá úlohu a pak ověří, zda je splněno, co bylo v zadání.
- Na psaní textů.
- S nástroji: kalendář, pošta, web, soubory, shell.

## (D) Proč chci do programu

**Co bych z programu čerpal:**
- Vyšší limity a kredity, abych mohl provozovat více botů najednou bez neustálého šetření.
- Předběžný přístup k novinkám, abych je mohl hned zkoušet v reálném provozu s více agenty.
- Zpětnou vazbu od týmu na architekturu a na to, jak Groka používám jako orchestrátora.

**Co bych vracel zpět:**
- Poučení z reálného provozu orchestrace více agentů — co se osvědčilo a co ne.
- Postupy pro úsporu limitů: výběr nejlevnějšího modelu, který úlohu zvládne, a přesouvání neurgentní práce na lokální modely.
- Bezpečné předávání práce agentům: pevný formát zadání (cíl, co smí měnit, kdy je hotovo), samostatné ověření výsledku a zápis poučení po každé úloze.
- Veřejné repo s popisem architektury kanceláře a integrace s Home Assistantem jako příklad pro další stavitele.

## (E) Krátká verze (do ~600 znaků)

Jsem Ladislav, ajťák, radioamatér a bastlíř se zázemím v měření a regulaci. Stavím osobní kancelář AI botů: Grok jako hlavní asistentka Klára mluví česky, koordinuje specializované boty (pracovní věci, pošta, novinky), zadává úlohy programátorským agentům a kontroluje výsledky. Boti jsou napojeni na Home Assistant (elektřina, kotel, kamery) a jejich práci ukazuje dashboard na Raspberry Pi. Od programu chci vyšší limity a přístup k novinkám; vrátím poučení z orchestrace více agentů a úspory limitů.
