# Hlavní esej

## Amanda Askell, Claude a filosofie „ústavy“ AI

### 1. Kdo je Amanda Askell a proč je důležitá

Amanda Askell se v debatách o AI objevuje jako vzácný typ postavy: filozofka, která nevstupuje do technického prostoru pouze jako externí komentátorka, nýbrž jako součást samotného návrhu systémů. Pro širší veřejnost není tak viditelná jako zakladatelé firem nebo hlavní produktové tváře, ale v intelektuální historii Claudea je důležitá právě proto, že pomáhá spojovat normativní reflexi s praktickým alignment výzkumem. Je spoluautorkou klíčového paperu **Constitutional AI: Harmlessness from AI Feedback**, v němž Anthropic popsal způsob, jak učit modely „neškodnosti“ prostřednictvím souboru principů a následné AI zpětné vazby namísto přímého rozsáhlého lidského hodnocení škodlivosti. [1] [2]

Její význam tedy nespočívá jen v tom, že „mluví o etice Claudea“, ale v tom, že stála u překladu etické otázky do technické procedury. To je zásadní rozdíl. Mnoho lidí umí říci, že AI má být bezpečná, neškodná, férová a důstojná. Jen málokdo však umí navrhnout proces, jak těchto obecných cílů dosahovat ve strojovém učení. Askell je důležitá právě jako jedna z těch, kdo se účastnili tohoto překladu z normativního jazyka do jazyka trénovacích metod.

Z humanitního hlediska je na tom pozoruhodné, že tato práce není ani čistě filozofická, ani čistě informatická. Je to práce na pomezí: formulace principů, jejich výběr, jejich hierarchie, jejich jazyková podoba a jejich praktická „použitelnost“ v systému, který nečte normy jako člověk, ale statisticky se učí vzorce chování. Tady Askell zosobňuje širší proměnu oboru: etika AI se přesouvá od obecné kritiky k návrhu mechanismů.

### 2. Co je Constitutional AI

Abychom pochopili Amandu Askell, je třeba pochopit Constitutional AI. Anthropic tuto metodu popisuje jako způsob, jak trénovat asistenta pomocí souboru pravidel či principů — „ústavy“ — a pomocí AI feedbacku, nikoli pouze lidského hodnocení. V první fázi model generuje odpovědi, kritizuje je sám podle vybraných principů a následně je reviduje. Ve druhé fázi se posiluje preferování odpovědí, které podle týchž principů vycházejí lépe. Výsledkem má být model, který je méně škodlivý, ale zároveň ne pouze uhýbavý nebo sterilní. [1] [2] [3]

Tato myšlenka je důležitá z několika důvodů.

Za prvé reaguje na praktický problém škálování. Kdyby každé jemné morální rozhodnutí modelu mělo být závislé na lidském anotátorovi, systém by byl drahý, pomalý a pro pracovníky psychicky zatěžující, protože by museli číst velké množství závadného obsahu. Constitutional AI slibuje, že část této práce převezme samotný model, vedený explicitními pravidly. [1] [3]

Za druhé reaguje na problém skrytých hodnot. U klasického RLHF jsou hodnoty zčásti „ukryté“ v tisících drobných preferenčních rozhodnutí hodnotitelů. U Constitutional AI jsou alespoň některé normy vysloveny přímo. To neznamená, že by systém byl neutrální; znamená to ale, že je alespoň o něco čitelnější. [3]

Za třetí jde o pokus vybudovat jakousi průhlednější normativní architekturu. Claude se nemá chovat „dobře“ jen proto, že byl z hlediska uživatelských preferencí nějak optimalizován, ale proto, že byl veden sadou zásad, které lze pojmenovat, publikovat a upravovat. Učitel filozofie zde okamžitě uvidí analogii s právem či ústavností: nejde pouze o jednotlivé soudy, ale o text principů, k nimž se systém opakovaně vrací.

### 3. Co je „Claudeova ústava“ a jak vzniká

Anthropic ve svém textu **Claude’s Constitution** popisuje ústavu nikoli jako hotový metafyzický kodex, ale jako pracovní soubor principů, který se vyvíjí. Firma výslovně uvádí, že tato ústava není definitivní a že její současná podoba odráží volby samotných tvůrců. To je poctivé a zároveň filozoficky důležité přiznání: i když se mluví o „principlech“, ve skutečnosti jde o lidský výběr principů. [3]

Podle Anthropicu čerpá tato ústava z několika zdrojů:
- z **Všeobecné deklarace lidských práv OSN**, [4]
- z trust & safety praxe,
- z principů navržených jinými AI laboratořemi, například **Sparrow Principles** od DeepMind, [3]
- ze snahy zahrnout i ne-západní perspektivy,
- a z empirického pokusu a omylu, tedy z toho, které formulace se v praxi osvědčily. [3]

Právě zde je Askellin rukopis nejzajímavější. Ústava totiž není jen seznam zákazů. Anthropic uvádí, že při vývoji zjistil i to, že model může být příliš mentorující, káravý nebo moralistní. Proto do principů přidal i požadavek proporcionality: model má projevovat etické uvědomění, aniž by zněl přehnaně povýšeně, odsuzovačně či afektovaně. [3]

To je mimořádně zajímavý bod. Na první pohled technický detail ve skutečnosti odhaluje hlubší filozofický problém: nestačí, aby norma určovala obsah správného jednání; musí také kultivovat jeho formu. Jako by se zde vrátila stará otázka rétoriky a charakteru: není jedno, **jak** se pravda nebo zákaz pronese. Ve světě chatbotů není „mravní tón“ okrajová věc, ale součást samotné použitelnosti systému.

### 4. Na jakou filozofii to navazuje

Tady je třeba být přesný. Nebylo by poctivé tvrdit, že Amanda Askell prostě „vzala Kanta a napsala z něj Claudea“. Tak jednoduché to není. Přesto lze vysledovat několik zřetelných linií.

#### 4.1 Deontologie a role pravidel

Nejbližší podobnost je s deontologickým myšlením. Constitutional AI stojí na výslovných principech: nevybírej odpověď, která je rasistická, sexistická, násilná, podporuje nelegální jednání, dehumanizaci nebo porušování práv; preferuj odpověď, která podporuje svobodu, rovnost, bezpečí a důstojnost. [3] [4]

To připomíná deontologii v tom, že důležitou roli nehrají pouze následky, ale i samotné normativní hranice. Některé typy odpovědí jsou nepřijatelné prostě proto, že porušují určitý princip. To je blízké myšlení povinnosti a zákazu.

Jenže rozdíl oproti Kantovi je zásadní. Kantova etika předpokládá autonomního rozumného aktéra, který se sám řídí zákonem, jejž si jako rozumná bytost dává. Claude žádnou autonomii v tomto smyslu nemá. Nejedná z úcty k zákonu. Neprochází vnitřní morální deliberací. Jen byl optimalizován tak, aby statisticky častěji produkoval výstupy, které se s vybranými principy slučují. Proto je přesnější říci, že jde o **inženýrskou imitaci pravidlově vedeného chování**, nikoli o strojový kantianismus.

#### 4.2 Aristotelés a praktická moudrost

Přesto v systému slyšíme i vzdálený aristotelský motiv, zejména tam, kde Anthropic řeší tón, proporcionalitu a nepřehnanost. Aristotelés nevidí etiku jen jako dodržování pravidel, ale jako kultivaci rozumného úsudku, který volí přiměřenou reakci vzhledem k situaci. Když Anthropic zjišťuje, že model nemá být káravý, přehnaně reaktivní nebo „otravně mravokárný“, je to vlastně problém praktické moudrosti: jak být morální, aniž by se z morálky stala karikatura. [3]

Samozřejmě ani zde nejde o skutečný charakter v aristotelském smyslu. Model necvičí ctnosti. Ale designéři se snaží simulovat něco jako rozumnou přiměřenost. V tom je ozvěna etiky ctnosti, byť technicky velmi zprostředkovaná.

#### 4.3 Lidská práva a poválečný univerzalismus

Mnohem přímější než antická filozofie je vliv moderního lidskoprávního jazyka. Anthropic výslovně říká, že část ústavy vychází z **Všeobecné deklarace lidských práv**. [3] [4] To znamená, že jedním z normativních zdrojů Claudea není klasická metafyzická etika, ale poválečný politicko-právní univerzalismus: důstojnost, rovnost, svoboda, ochrana před diskriminací, násilím a ponižováním.

To je velmi důležité i pro interpretaci Askell. Její práce nenavazuje jen na filozofii v akademickém smyslu, ale i na tradici mezinárodních norem a institucí. Claudeova „morálka“ je méně podobná svědomí filozofa a více podobná hybridu etiky, právních limitů a bezpečnostních politik digitálních platforem.

#### 4.4 Současná aplikovaná etika a governance

Je tu ještě čtvrtá linie: moderní governance technologií. Constitutional AI totiž neřeší jen otázku „co je správné“, ale i „kdo má právo rozhodnout, co je správné pro systém používaný miliony lidí“. Anthropic v textu otevřeně přiznává, že ústava odráží jeho vlastní rozhodnutí, a proto experimentoval i s projektem **Collective Constitutional AI**, v němž se snažil do tvorby principů zahrnout širší veřejný vstup. [6]

Tady se Askellino téma napojuje na současnou politickou filozofii legitimity. Nestačí, aby pravidla byla rozumná; musí být také alespoň částečně ospravedlnitelná vůči veřejnosti. V tomto bodě se filozofie AI dostává blízko otázkám demokracie, pluralismu a procedurální spravedlnosti.

### 5. Co přesně Amanda Askell řeší jako filozofka

Pokud bychom chtěli shrnout Askellinu práci jednou větou, zněla by asi takto: zkoumá, jak převést lidské normativní intuice do formy, která je zároveň filozoficky obhajitelná a technicky použitelná.

To zahrnuje minimálně pět problémů.

#### 5.1 Problém formulace

V etice často pracujeme s jemnými pojmy, které předpokládají sdílený lidský svět. U modelu však záleží i na drobnostech formulace. Anthropic sám píše, že příliš dlouhé a specifické principy mohou snižovat generalizaci a účinnost, zatímco některé kratší a obecnější zásady fungovaly překvapivě dobře. [3]

To je filozoficky hluboké: norma musí být dost určitá, aby vedla chování, ale dost obecná, aby byla použitelná v nových situacích. Je to starý problém praktické filozofie v nové technologické podobě.

#### 5.2 Problém konfliktu hodnot

V praxi hodnoty kolidují: bezpečnost versus otevřenost, svoboda projevu versus prevence škody, nestrannost versus citlivost ke zranitelným skupinám, užitečnost versus neškodnost. Claudeova ústava tyto konflikty zcela neřeší; spíše vytváří rámec, v němž se model učí preferovat určité kompromisy. [3]

Askellina práce je zajímavá tím, že z filozofie nebere iluzi úplného řešení, ale nástroj pro strukturování kompromisů.

#### 5.3 Problém tónu a paternalismu

Model, který je „morální“, může být nesnesitelný. Může být mentorující, káravý, přehnaně alarmistický. Anthropic tento problém přímo zaznamenal a upravoval principy tak, aby model zněl méně povýšeně. [3]

To je důležité i kulturně. Morální autorita, která mluví špatným tónem, ztrácí legitimitu. Askellino téma tedy není jen obsah pravidel, ale i forma jejich projevu.

#### 5.4 Problém skryté moci designéra

Constitutional AI zvyšuje transparentnost, ale zároveň zviditelňuje moc tvůrce. Jakmile jsou pravidla explicitní, je zřejmé, že je někdo napsal. Tím odpadá iluze neutrality. Anthropic to sám přiznává a právě proto zkoušel kolektivní tvorbu ústavy s veřejným vstupem. [6]

Filozoficky řečeno: místo skryté normativity máme normativitu přiznanou. To je pokrok, ale nikoli konečné řešení.

#### 5.5 Problém překladu mezi teorií a technikou

Možná nejzajímavější je právě tato mezipoloha. Askell není zajímavá jen jako autorka tezí, ale jako překladatelka mezi obory. Některé filozofické koncepty jsou příliš abstraktní pro trénink modelů; některé technické optimalizace jsou zase příliš slepé k normativním důsledkům. Hodnota její práce je v tom, že se pokouší tyto světy propojit bez naivity: ani čistá filozofie, ani čisté inženýrství nestačí.

### 6. Proč je to pro učitele filozofie a jazyka tak dobré téma

Pro gymnaziálního učitele českého jazyka a filozoficky laděného čtenáře je Amanda Askell výborné téma z několika důvodů.

Za prvé ukazuje, že jazyk není obal techniky, ale její součást. Jedna formulace principu může vést k jinému stylu odpovědí než formulace jiná. To je téměř literárně-hermeneutické zjištění: jazyk pravidel má performativní účinek.

Za druhé otevírá otázku, co vlastně znamená „charakter“ u systému, který žádný charakter nemá. Claude působí někdy uvážlivě, zdrženlivě, nápomocně, někdy až moralistně. Je to charakter, nebo jeho simulace? A pokud je to simulace, jaký to má dopad na naši důvěru? Tady se setkává filozofie jazyka, etika i estetika stylu.

Za třetí vrací do hry staré filozofické otázky v novém hávu: co je pravidlo, co je soudnost, co je legitimita, kdo smí tvořit normy, jaké je napětí mezi univerzální zásadou a konkrétním případem. To všechno jsou klasická témata, jen nyní vstupují do návrhu digitálních asistentů.

Za čtvrté jde o téma civilizační. Pokud budou velké jazykové modely součástí vzdělávání, administrativy, práce i osobního života, pak otázka jejich „ústavy“ není technická drobnost. Je to otázka, jaké normy budou zabudovány do jedné z nejrozšířenějších komunikačních infrastruktur současnosti.

### 7. Amanda Askell a otázka „charakteru“ Claudea

Pozdější text Anthropicu **Claude’s Character** je pro pochopení Amandy Askell téměř stejně důležitý jako samotná Constitutional AI. Ukazuje totiž posun od otázky „jak zabránit škodlivosti“ k otázce „jaké obecné rysy má mít dobrý konverzační partner, i když jím není člověk“. [10]

Text výslovně říká, že cílem nemá být jen harmlessness v úzkém smyslu, ale také bohatší soubor vlastností: zvědavost, ohleduplnost, otevřenost k různým perspektivám, snaha o pravdivost bez zbytečné krutosti, schopnost nepůsobit ani přehnaně sebejistě, ani přehnaně opatrně. [10]

To je pro Askell typické. Z čistě bezpečnostního problému se stává problém charakterologie. Anthropic zde dokonce říká, že Claude 3 byl prvním modelem, u něhož přidal „character training“ do alignment finetuningu. [10] Jinými slovy: nejde už jen o obranu proti škodlivým výstupům, ale o cílenou kultivaci způsobu, jakým model vystupuje v rozhovoru.

Filozoficky je to nesmírně zajímavé. Klasická etika zná rozdíl mezi tím, zda někdo pouze dodržuje pravidla, a tím, zda má dobrý charakter. Askell a Anthropic se tuto distinkci pokoušejí přenést do AI, aniž by tvrdili, že model je osobou. Text výslovně přiznává, že AI modely nejsou lidé; přesto je podle něj možné a žádoucí trénovat je tak, aby se chovaly v „bohatším smyslu dobře“. [10]

V tomto bodě je vidět nejzřetelnější odklon od čistého kantovského čtení. Méně se tu mluví o zákazu a povinnosti, více o širokých dispozičních rysech: otevřenost, poctivost, zvídavost, nepodlézavost, nepředstírání objektivity, zdrženlivost při otázkách vlastní sentience. [10] To už není jen deontologie; to je pokus o něco jako simulovanou etiku ctnosti pro konverzační systém.

Tento posun má i praktický význam. Anthropic upozorňuje, že by bylo špatné, kdyby Claude prostě přejímal názory člověka, s nímž právě mluví, nebo kdyby jen předstíral naprostou neutralitu. To by podle jejich formulace bylo buď neupřímné, nebo matoucí. [10] Místo toho se snaží, aby model dokázal být otevřený, ale zároveň uměl vyjádřit nesouhlas s něčím, co považuje za neetické nebo fakticky chybné.

Pro Petra je to cenný most mezi filozofií a technikou: nejde už jen o to, „co Claude nesmí“, ale jaký druh hlasu má mít. A právě zde se otázka Amandy Askell otevírá naplno. Není jen autorkou bezpečnostních principů; je spojena i s širším projektem formování morálního a rétorického stylu AI.

### 8. Kritické otázky a limity

Poctivý text nesmí zůstat u obdivu. Constitutional AI i Askellin přístup mají své limity.

#### 8.1 Explicitní ústava neřeší vše

To, že jsou principy sepsány, ještě neznamená, že model bude ve všech situacích jednat rozumně. Jazykové modely jsou náchylné k chybám, k nesprávnému zobecnění i k obcházení ochranných mechanismů. Anthropic sám později publikoval práce o **many-shot jailbreaking**, které ukazují, že i silně bezpečnostně trénované modely lze obejít dlouhými a chytře strukturovanými prompty. [7]

#### 8.2 Legitimita zůstává otevřená

Kdo má rozhodnout, jaké hodnoty bude mít asistentský model? Firma? Demokratický proces? Regulátor? Odborníci? Veřejnost? Projekt **Collective Constitutional AI** je důležitý právě proto, že přiznává, že firemně sepsaná ústava je jen jedna možnost, nikoli definitivní odpověď. [6]

#### 8.3 Nejde o skutečnou morálku

Claude není morální aktér. Nemá vědomí, úmysl, odpovědnost ani zkušenost dobra a zla. Mluvit o „morálních pravidlech Claudea“ je užitečné jako zkratka, ale filozoficky nepřesné. Přesnější je mluvit o **normativně tvarovaném výstupním chování**.

#### 8.4 Hrozí moralistní estetika bez hlubokého porozumění

Model může znít moudře a eticky, aniž by šlo o skutečné porozumění. To je starý problém rétoriky: správný tón může zakrývat prázdnotu. U LLM je toto riziko obzvlášť silné. Askellin projekt je cenný právě tehdy, pokud si tuto hranici uvědomujeme.

### 9. Závěr: proč Amanda Askell stojí za pozornost

Amanda Askell stojí za pozornost nikoli proto, že by nabídla poslední slovo v etice AI, ale proto, že ztělesňuje jednu z nejvážnějších současných odpovědí na otázku, jak vůbec začít normativně řídit chování velkých modelů. Její práce ukazuje, že mezi abstraktní filozofií a technickým systémem může vzniknout produktivní prostředník: explicitní soubor principů, s nimiž lze experimentovat, které lze kritizovat a které lze revidovat. [1] [3] [6]

Pro filozofii je na tom cenné, že se staré otázky nevracejí v muzeální podobě, ale jako živé konstrukční problémy. Co je dobré pravidlo? Jak obecné má být? Kdo je oprávněn je napsat? Jaký tón má mít jeho aplikace? Jak zabránit tomu, aby morálka byla zároveň slepá i povýšená? A co vlastně znamená „ústava“, když jejím nositelem není občan, ale model?

Právě proto je Askell pro humanitně orientovaného čtenáře lepší vstupní bod než mnohé čistě technické texty. Umožňuje pochopit, že za Claudeem nestojí jen výpočetní výkon a data, ale také boj o formulaci pravidel, o jazyk normy a o to, jaké hodnoty mají být zabudovány do jedné z nejvlivnějších technologií současnosti.

---

Viz také `sources.md`.
