# PromptMotion 0.6 • https://promptmotion-nine.vercel.app/

A AI Studio, provider da ka zaɓa zai rubuta HTML, CSS da Canvas JavaScript dangane da prompt.
Zaɓi scene → Edit → Edit scene code → Test & apply don gyara code.
HTML yana saman Canvas. JS yana karɓar ctx, w, h, t, p, duration da scene.
Saka CSS variables ta return. Kada a yi amfani da DOM ko external libraries
a cikin JS. Ka buɗe project daga wanda ka amince da shi kawai.


Buɗe index.html a browser don fara editing. Babu build ko backend.
Idan kana son install a Android ko computer, sai ka fara buɗe manhajar ta HTTPS
ko localhost. Ajiye fayilolin nan a wuri ɗaya. Idan ba ka son hosting ko kaɗan,
yi amfani da HTML kai tsaye. Browser ba zai ba da damar install daga file:// ba.

Don gwajin PWA a kwamfuta mai Python 3, daga wannan folder:
`python3 -m http.server 8080 --bind 127.0.0.1`
Buɗe http://localhost:8080 a Chrome, jira ya gama lodawa, danna alamar install
ko zaɓi Install app a menu. Bayan ya gama cache, editing yana aiki offline.
A Android, localhost ɗin kwamfuta ba zai yi aiki a wayarka ba. Yi amfani da
HTTPS mai static files, ko localhost a wayar kanta.

## Hanyar amfani
1. Fara da + Scene ko AI Studio. Zaɓi clip, sannan Edit → Apply changes.
   Saka daƙiƙa 1 zuwa 180 a Seconds ko ka rubuta “daƙiƙa 45” a prompt.
   Idan ka saka lokaci da hannu, Use prompt time zai dawo da na prompt.
   Zaɓi scene ka ja gefen hagu ko dama don rage tsawonsa. Trim yana ba ka
   damar cire tsakiya tare da sauti. Ma’aunin timeline zai tsaya yadda yake.
2. Trim → From da To → Delete range. Keep only range yana barin yankin da ka zaɓa.
   Cire alamar Trim music and voice idan kana son ka bar sautinka yadda yake.
   Undo zai mayar da abin da aka datse kafin ka rufe project.
3. Audio da Voice suna karɓar fayilolin na'urarka. Saita volume, trim da start.
4. Settings na ɗaukar API keys na providers da dama. Zaɓi model
   mai karɓar hoto da JSON, da ElevenLabs voice ID. Ba sai ka saka keys don
   manual editing ba. Ka yi amfani da keys masu iyaka a na'urar da ka amince da ita.
5. AI Studio yana aika prompt da skill da plugins da aka kunna zuwa provider. Idan ka kunna Auto-review,
   Visual review yana aika hotuna uku na kowane scene. Code review yana aika code da sakamakon gwaji ba tare da hotuna ba. Idan ka kunna voice,
   ElevenLabs na karɓar rubutun narration na duka project. Waɗannan suna buƙatar
   intanet kuma providers na iya cajar kuɗi. Wasu browsers ko providers na iya
   hana direct API requests. Kada ka saka sirri a prompt ko skill.
6. Zaɓi No skill a AI Studio ko Skills idan ba ka son amfani da skill.
   Za ka iya kashe plugins daban ta cire alamar zaɓi daga sunayensu.
   Skills → Import plugin ZIP or file yana adana kowane nau’in fayil a browser.
   Ba a iyakance yawan fayiloli ba. Ana buƙatar isasshen sarari a na’urarka.
   Buɗe sunan fayil don ganin rubutu, ka zaɓi abin da AI zai karanta kafin
   Install & enable. Ana iya karanta UTF-8 har 8 MiB a kowane fayil.
   Danna Original don sauke cikakken ZIP. Don dawo da fayilolin da aka tsallake
   a tsohuwar siga, sake shigar da ZIP ɗin ka danna Replace & enable.
   Download sample ZIP zai samar da misalin Hausa Motion a na'urarka.
   Settings → Motion provider. Saka keys ɗaya bayan ɗaya, danna Save & use
   provider. Za ka iya sauya provider ko model daga AI Studio. Idan babu jerin
   models sai ka saka Model ID da hannu. Custom da Cursor suna buƙatar URL na
   HTTPS mai goyon bayan OpenAI Chat Completions da Bearer key. Tabbatar da
   adireshin kafin Find models. Reload yana share jerin models.
7. My projects (alamar folder) → New blank project. Za a ajiye projects,
   prompt da waƙa da voice-over a IndexedDB a wannan browser. Jira alamar
   kore kafin rufewa. JSON na export bai ƙunshi audio ko password ba.
   Create browser password → sa kalmar sirri mai akalla haruffa 8. A Settings,
   zaɓi API key storage → Forget after… ka sa mintuna, sa’o’i ko kwanaki.
   Save & use provider yana sake fara ƙirga lokacin dukkan keys har da na murya.
   Remember until I clear keys yana ajiyewa har sai ka goge keys.
   Idan ba ka zaɓa ba, keys za su goge a reload. Lock now yana kulle wannan tab.
   Babu hanyar dawo da password idan ka manta. Idan ka goge site data,
   ka koma wani browser ko ka yi amfani da incognito ba za ka ga ajiyar ba.
   Yi aiki a tab guda ɗaya. Babu cloud sync. Ana bukatar a bar app a buɗe yayin
   generation da export. Ajiyar tana riƙe sakamakon da ya riga ya kammala.
8. Danna Export. Bar app a buɗe har sai an gama. Browser ke ƙayyade format.
   WebM ko MP4 idan yana samuwa. Audio da ya wuce ƙarshen video zai yanke.
   Auto-review ba ya tabbatar da gyara duka kurakurai. Ka duba kafin export.

Source: index.html (HTML, CSS, JS, Canvas and Web Audio), sw.js (offline cache),
manifest.webmanifest and two app icons. Includes fflate 0.8.2 (MIT) for offline ZIP import and export.
