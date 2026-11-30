# Humanizer (svenska)

Humanizer-sv gör AI-skriven svensk text så att den låter som om en människa skrev den, utan att ändra vad den säger. Den bygger på [blader/humanizer](https://github.com/blader/humanizer), som i sin tur bygger på Wikipedias [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), och lägger till det som är typiskt för AI-text på svenska: anglicismer, engelsk typografi, engelsk rubriksättning och myndighetssvenska. Den fungerar i Claude Code, Codex och andra agenter som stöder färdigheter (skills).

**Före:**
> Vi är otroligt glada att kunna presentera delade utkast! 🚀 I månader drunknade vårt eget team i filer som hette slutversion_v7.docx — och vi visste att det måste finnas ett bättre sätt. Nu kan två personer redigera samma dokument samtidigt, och varje ändring syns direkt för båda. Det är inte bara en funktion; det är ett helt nytt sätt att samarbeta. Kommentarer förblir förankrade i exakt den mening de refererar till, även när texten runt dem utvecklas. Och det bästa av allt? Det finns tillgängligt i dag på alla planer, helt kostnadsfritt. Låt det sjunka in.

**Efter:**
> Nu finns delade utkast. Vårt eget team satt i månader med en hög filer med namn som slutversion_v7.docx och fick till slut nog. Två personer kan redigera samma dokument samtidigt och ser varandras ändringar direkt. En kommentar sitter kvar på den mening den gäller, även när texten runt den skrivs om. Delade utkast finns från i dag i alla abonnemang och kostar ingenting.

Efter-texten är skriven av färdigheten själv, utan handpåläggning.

Humanizer-sv redigerar för mänskliga läsare. Den försöker inte lura AI-detektorer.

## De fem starkaste tecknen

Det här är de vanligaste tecknen på AI-text, och Humanizer-sv skriver om dem vid första träff:

1. **Inte X utan Y:** "Det är inte bara en funktion, det är ett skifte."
2. **Enradiga slutrepliker:** "Låt det sjunka in."
3. **Talesätt som låter djupa:** "I grund och botten handlar det om..."
4. **Uppvärmning före poängen:** "Låt oss dyka in." "Ärligt talat?" "Det svåra är..."
5. **Att argumentera mot ingen:** "Jag säger inte att X, men..."

Humanizer-sv letar efter [26 mönster](#de-26-mönstren) totalt.

## Installation

När den är installerad kör du den med `/humanizer-sv`.

### Claude Code

```text
/plugin marketplace add itzaks/humanizer-sv
/plugin install humanizer-sv@humanizer-sv
```

Eller med Skills CLI:

```bash
npx skills add itzaks/humanizer-sv --global --agent claude-code
```

### Codex

```bash
npx skills add itzaks/humanizer-sv --global --agent codex
```

### pi

```bash
pi install git:github.com/itzaks/humanizer-sv
```

### Claude.ai och Claude Desktop

Ladda ner repot som ZIP (**Code → Download ZIP**) och ladda upp det som en färdighet under Inställningar.

### Andra agenter

```bash
npx skills add itzaks/humanizer-sv --global --agent '*'
```

Utelämna `--global` för att bara installera i det aktuella projektet. För en agent som Skills CLI inte täcker, kopiera `SKILL.md` till agentens mapp för färdigheter.

Den svenska och den engelska versionen kan installeras samtidigt; de heter `humanizer-sv` och `humanizer`.

## Användning

Anropa färdigheten direkt:

```
/humanizer-sv

[klistra in din text här]
```

Eller be om det med vanliga ord:

```
Få den här texten att låta mindre AI-skriven: [din text]
```

För att skriva om en fil, ange sökvägen:

```
Gör prosan i docs/lansering.md mer mänsklig
```

### Matcha din röst

Lägg till ett skrivprov så låter omskrivningen som du:

```
/humanizer-sv

Här är ett prov på hur jag skriver:
[klistra in två eller tre stycken av din egen text]

Skriv nu om den här texten:
[klistra in AI-texten]
```

Humanizer-sv följer provets rytm, ordval, interpunktion och avsiktliga egenheter, även tankstreck om du använder dem.

## Hur den fungerar

En språkmodell skriver det som mest sannolikt kommer härnäst, så den väljer som standard det som passar flest läsare och ämnen. En människa väljer för en läsare och ett ämne. Varje tecken som Humanizer-sv letar efter är en form av standardvalet: en mening som signalerar vikt i stället för att tillföra ett faktum, rytm eller formatering efter regel, ett vanligt faktum klätt som avgörande, rester från chatten eller ett svar som förklarar om det läsaren redan vet. På svenska kommer engelskan dessutom igenom: översatta vändningar, engelska citattecken och decimalpunkter, och rubriker med stor bokstav på varje ord.

Humanizer-sv markerar varje tecken den hittar, starkast först. Den skriver ett utkast, granskar det mot mönstren och mot originalets påståenden och skriver sedan den slutliga versionen. Personliga texter behåller skribentens åsikter och egenheter; fakta- och myndighetstext blir neutral och enkel, i linje med klarspråk. Informell mänsklig text, som chattmeddelanden och arga recensioner, lämnas i fred om inte två orelaterade tecken dyker upp tillsammans.

## De 26 mönstren

Mönstren är numrerade från starkast och vanligast till svagast. De fem första räcker för en ändring vid första träff. Ett mönster märkt *svagt ensamt* kräver andra tecken i samma stycke, eftersom en noggrann skribent kan använda vilket som helst av dem med flit.

### A. Iscensätta i stället för att säga

| # | Mönster | Före | Efter |
|---|---------|------|-------|
| 1 | **Inte X utan Y** | "Det är inte bara X, det är Y", "Det betyder inte X. Det betyder Y." | Säg poängen rakt ut |
| 2 | **Enradiga slutrepliker och dramatiska fragment** | "Det är den verkliga vinsten." efter varje avsnitt; "Detta visar vikten av..."; "Ingen nostalgi. Ingen förförståelse."; "Sammanfattningsvis..." | Stryk slutrepliken som upprepar; slå ihop fragment till ett konkret påstående |
| 3 | **Talesätt som låter djupa** | "I grund och botten handlar det om...", "Symmetri är förtroendets språk" | Ersätt talesättet med det konkreta påståendet |
| 4 | **Uppvärmning före poängen** | "Låt oss dyka in", "Ärligt talat? Det beror på...", "Det svåra är..." | Ta bort uppvärmningen och säg poängen |
| 5 | **Att argumentera mot ingen** | "Jag säger inte att...", "Det kan vara frestande att..." | Ta bort invändningen ingen gjort; behåll ett verkligt påstående |

### B. Rytm efter regel

| # | Mönster | Före | Efter |
|---|---------|------|-------|
| 6 | **Påtvingade tretal** | "innovation, inspiration och insikter" | Så många led som innehållet behöver |
| 7 | **Upprepade satsinledningar** | "Hon lade märke till... Hon lade märke till... Hon sparade..." | Slå ihop meningarna eller byt subjekt |
| 8 | **Tankstreck som universalbindemedel** (*svagt ensamt*) | "policyn — som infördes utan förvarning — berör" | Punkt, komma, kolon eller parentes; aldrig långt tankstreck (—) |
| 9 | **Staplade reservationer** (*svagt ensamt*) | "skulle potentiellt möjligen kunna hävdas" | Behåll bara reservationer som källan stöder |
| 10 | **Anglicismer och direktöversättningar** (*svagt ensamt*) | "i slutet av dagen", "ta ägarskap", "på daglig basis", "adressera problemet" | Skriv som en svensk skulle säga det |
| 11 | **Passiv form och substantivsjuka** (*svagt ensamt*) | "Det rekommenderas att", "genomförandet av en utvärdering" | Aktiv form och verb, i linje med klarspråk |

### C. Uppblåsning och lånad auktoritet

| # | Mönster | Före | Efter |
|---|---------|------|-------|
| 12 | **Överanvända AI-ord** | "avgörande... landskap... sömlös... belysa" | Enkla ord |
| 13 | **Uppblåst betydelse** | "markerade en avgörande vändpunkt", "Trots dessa utmaningar fortsätter...", "Framtiden ser ljus ut" | Behåll faktumet, stryk betydelsen |
| 14 | **Vag koppling eller förknippning** | "förknippad med", "i samband med" | Namnge relationen om du vet den |
| 15 | **Påhängda vilket-satser** | "vilket understryker... något som speglar..." | Behåll bara det källan stöder |
| 16 | **Säljspråk** | "inbäddat i den hisnande regionen", "en gömd pärla!" | Säg vad saken är |
| 17 | **Lånad auktoritet** | "Experter menar...", "citerad i DN, SvD, SVT och SR" | Namnge en verklig källa och vad den sa, eller stryk |
| 18 | **Att undvika är och har** | "fungerar som... erbjuder... kan stoltsera med" | "är... har" |

### D. Formatering efter regel

| # | Mönster | Före | Efter |
|---|---------|------|-------|
| 19 | **Fetstil som dekoration** | "**OKR**, **KPI:er**"; "**Prestanda:** Prestandan förbättrades" | Ta bort fetstilen; gör listan till löptext |
| 20 | **Dekorativa rubriker** | "Strategiska Förhandlingar Och Partnerskap", "🚀 Lanseringsfas:" | Stor bokstav bara först; inga emojier eller pilar |
| 21 | **Engelsk typografi: citattecken, tal och datum** (*svagt ensamt*) | `“så här”`, `3.5%`, `1,250,000`, `September` | `”så här”`, `3,5 %`, `1 250 000`, `september` |

### E. Rester från chatten och utkastet

| # | Mönster | Före | Efter |
|---|---------|------|-------|
| 22 | **Chattrester** | "Bra fråga! ... Hoppas detta hjälper!" | Ta bort omslaget, behåll innehållet |
| 23 | **Förbehåll om kunskapsgränser och gissningar** | "Även om detaljerna är begränsade i tillgängliga källor tycks..." | Säg vad källan inte visar, eller stryk |
| 24 | **En rubrik som upprepas i första meningen** | "## Prestanda" + "Hastighet spelar roll." | Låt rubriken göra jobbet |
| 25 | **Att skriva om dokumentet i stället för ämnet** | "Funktionen lades till för att ersätta...", "Tabellen nedan jämför..." | Beskriv ämnet |

### F. Att skriva för fel läsare

| # | Mönster | Före | Efter |
|---|---------|------|-------|
| 26 | **Att förklara om det läsaren redan vet** | Ett svar som går igenom hela felsökningen innan beslutet | Börja med beslutet |

## Källor

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), underhållen av [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup), är källan till mönsterlistan.
- [blader/humanizer](https://github.com/blader/humanizer) är den engelska färdighet som den här versionen bygger på.
- Språkrådets *Svenska skrivregler* för tankstreck, citattecken, tal och datum, och klarspråksarbetet vid Institutet för språk och folkminnen för passiv form och substantivsjuka.
- El Attar, Dönmez, Maurer och Falenska, ["A Systematic Analysis of Linguistic Features in AI-Generated English Text Detection Across Domains and Models"](https://arxiv.org/abs/2606.04177) (2026), för förbehållet att de flesta signaler varierar med modell och texttyp.

## Versionshistorik

Se [CHANGELOG.md](CHANGELOG.md).

## Licens

MIT. Den ursprungliga Humanizer är skriven av [blader](https://github.com/blader).
