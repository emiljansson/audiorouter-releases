# AudioRouter

**Ljudrouting för Mac, Windows och snart Linux. Koppla vilket ljud som helst till vilken utgång som helst, med mätare, EQ och effekter på vägen.**

[Ladda ner senaste versionen](https://github.com/emiljansson/audiorouter-releases/releases) · [English below](#english)

---

## Vad är AudioRouter?

AudioRouter är ett kopplingsbord för datorns ljud. Ljud från program, ljudkort, virtuella kablar och nätverket kommer in under **FRÅN**, och du drar det till de utgångar du vill under **TILL**. Det fungerar som en patchpanel och en liten mixer i ett och samma fönster.

**Det här kan den i dag:**
- 🔀 **Routing** mellan program, ljudkort och virtuella ljudenheter (BlackHole på Mac, VB-CABLE på Windows)
- 📊 **Nivåmätare** på alla in- och utgångar
- 🎚 **EQ och effekter** per kanal, plus en **feedbackanalys** som hjälper dig hitta rundgång
- 🎧 **PFL/Cue** för att lyssna på en enskild kanal
- 💾 **Scener och backup** så att en uppsättning kan sparas och laddas tillbaka
- 📡 **NDI** för ljud över nätverket mellan datorer
- 🌐 **Dante** via Audinates Dante Virtual Soundcard (DVS)
- 🪟 **Appljud på Windows 11**: välj vilken utgång ett enskilt program ska spela till

## Ladda ner

Gå till [Releases](https://github.com/emiljansson/audiorouter-releases/releases) och välj fil för ditt system:

| System | Fil |
|---|---|
| Windows 10/11 | `AudioRouter-Windows-betaN-setup.exe` |
| macOS | `AudioRouter-Mac-betaN.dmg` |
| Linux | `AudioRouter-Linux-betaN` (kommer) |

Varje release har filens **sha256** så att du kan kontrollera nedladdningen.

**Virtuella ljuddrivrutiner installeras separat:** [BlackHole](https://existential.audio/blackhole/) på Mac och [VB-CABLE](https://vb-audio.com/Cable/) på Windows. NDI kräver NDI Runtime/Tools, och Dante kräver en licens för Dante Virtual Soundcard.

## Uppdateringar

AudioRouter frågar den här sidan om det finns en ny version. Det sker vid start och när du trycker på **Check for update**. Inget annat än en vanlig hämtning av filen `latest.json` skickas. Hittas en ny version visas vad som är nytt och en länk för nedladdning.

## Status

AudioRouter är i **beta**. Versionerna här är förhandsversioner för test. Spara gärna din uppsättning innan du uppdaterar, och hör av dig om något strular.

Källkoden finns inte i det här repot. Här ligger bara installationsfiler och uppdateringsfilen.

## Om mig

Jag heter **Emil Jansson** och bygger AudioRouter. Jag ville ha ett enkelt och snyggt sätt att flytta ljud mellan program, ljudkort och nätverk på alla mina datorer, oavsett om det är Mac eller PC. När inget verktyg gjorde allt det började jag bygga ett eget.

Synpunkter och felrapporter är varmt välkomna under [Issues](https://github.com/emiljansson/audiorouter-releases/issues).

---

<a id="english"></a>
## English

**AudioRouter** is a patch bay and small mixer for your computer's audio, for macOS, Windows and (soon) Linux. Sources from apps, audio interfaces, virtual cables and the network appear under **FROM**, and you route them to any output under **TO**.

**Features:** routing between apps, interfaces and virtual devices (BlackHole on Mac, VB-CABLE on Windows) · level meters on every input and output · per-channel EQ and effects with a feedback analyser · PFL/cue · scenes and backup · NDI audio over the network · Dante via Dante Virtual Soundcard · per-app output selection on Windows 11.

**Download:** pick your file under [Releases](https://github.com/emiljansson/audiorouter-releases/releases). Each release lists the file's sha256. Virtual audio drivers (BlackHole, VB-CABLE), NDI Runtime and Dante Virtual Soundcard are installed separately.

**Updates:** the app checks `latest.json` on this page at startup and when you press **Check for update**. Nothing else is sent.

**Status:** beta. These are preview builds for testing. Source code is not in this repository.

**About me:** I'm **Emil Jansson**, and I build AudioRouter because I wanted one clean way to move audio between apps, interfaces and the network on all my computers, Mac and PC alike. Feedback and bug reports are welcome under [Issues](https://github.com/emiljansson/audiorouter-releases/issues).
