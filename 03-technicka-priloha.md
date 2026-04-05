# Technická příloha

## Constitutional AI, safety tým Anthropicu a technické souvislosti

### 1. Jak Constitutional AI funguje technicky

V základním paperu Anthropic popisuje dva kroky. [1] [2]

**První krok: self-critique a revision v supervised phase**
- vezme se základní model,
- model odpoví na prompt,
- následně je vyzván, aby svou odpověď zkritizoval pomocí jednoho principu z ústavy,
- pak odpověď přepíše,
- a na těchto revidovaných odpovědích se dále dotrénuje.

**Druhý krok: RLAIF — reinforcement learning from AI feedback**
- model vygeneruje dvě varianty odpovědi,
- jiný model nebo tentýž model v roli hodnotitele vybere lepší variantu podle ústavního principu,
- z těchto preferencí vzniká preference model,
- a ten pak slouží jako reward signal pro reinforcement learning.

Klíčové je, že lidská práce zcela nemizí; jen se přesouvá. Lidé už nemusí u každého jednotlivého výstupu ručně označovat škodlivost, ale stále určují výchozí ústavu, prompty, evaly a auditní rámec.

### 2. Proč to bylo pro Anthropic atraktivní

Anthropic od začátku rámoval svou práci triádou **helpful, honest, harmless**. [9] Constitutional AI je zvlášť zaměřena na složku harmlessness, ale ve veřejném popisu se ukazuje, že firma ji chápe i jako nástroj větší steerability a transparentnosti. [3]

Výhody:
- méně přímé expozice lidských anotátorů závadnému obsahu, [1]
- lepší škálování,
- explicitnější normy,
- možnost rychle upravit chování změnou principů,
- potenciálně lepší generalizace než u čistě crowdsourcovaného RLHF.

### 3. Amanda Askell a posun od constitution k character

Pro technické pochopení vývoje Anthropicu je důležitý i pozdější text **Claude’s Character**. Ten ukazuje, že alignment se v Anthropicu neomezuje jen na blokování škodlivosti, ale míří i k jemnějším dispozičním vlastnostem modelu: zvídavosti, poctivosti, otevřenosti, nepodlézavosti a uvážlivému tónu. [10]

Technicky je zajímavé, že Anthropic popisuje character training jako variantu Constitutional AI. Model dostává seznam charakterových rysů, generuje relevantní konverzační situace, vytváří možné odpovědi, sám je seřazuje podle souladu s těmito rysy a z těchto dat se následně trénuje preferenční model. [10]

Jinými slovy: Askellino téma se neposouvá jen obsahově, ale i metodologicky. Původní ústava pravidel pro harmlessness se rozšiřuje do rámce, v němž lze jemně dolaďovat i širší styl chování modelu.

### 4. Co je na tom technicky křehké

Constitutional AI není neprůstřelná. Delší kontexty a silnější in-context learning otevírají nové cesty jailbreakům. Anthropic ve výzkumu **many-shot jailbreaking** ukázal, že velké množství demonstrací škodlivého chování v promptu může přebít bezpečnostní natrénování modelu. [7]

To znamená, že „ústavní“ chování není pevné jako právní povinnost, ale spíš statistická tendence, kterou lze v některých podmínkách přeladit. Z praktického hlediska to vedlo Anthropic k dalším vrstvám safeguardů.

### 5. Přesah k novějším safeguardům: Constitutional Classifiers

Pozdější práce **Constitutional Classifiers** navazuje na stejnou ideu ústavy, ale neaplikuje ji jen na generování hlavního modelu. Místo toho používá ústavně definované třídy škodlivého a neškodlivého obsahu k tréninku vstupních a výstupních klasifikátorů. Ty pak filtrují pokusy o jailbreak a nebezpečné odpovědi. [8]

To je důležité: Anthropic se od jediné „morální ústavy modelu“ posouvá k vrstvené architektuře bezpečnosti.
- jedna věc je alignment samotného modelu,
- druhá věc jsou okolní safeguardy,
- třetí věc jsou evaluace a red teaming.

Jinými slovy: samotná konstituce nestačí; musí být součástí širšího bezpečnostního stacku.

### 6. Vztah k safety teamu Anthropicu

Z veřejných materiálů plyne, že Anthropic rozlišuje několik výzkumných a bezpečnostních linií: **Alignment**, **Interpretability**, **Societal Impacts** a **Frontier Red Team**. [5] Constitutional AI spadá primárně do alignment logiky, ale dotýká se všech ostatních:
- **Interpretability**: chceme rozumět, co model dělá uvnitř;
- **Alignment**: chceme, aby se choval podle žádoucích principů;
- **Societal Impacts**: chceme zkoumat, jak normy fungují v reálném světě;
- **Red Teaming / Safeguards**: chceme vědět, jak lze pravidla obejít.

### 7. Co je technicky podstatné

Pokud to chceš číst „pod kapotou“, nejzajímavější není jen ústava sama, ale tato trojice:
1. **specifikace principů** — co chceme,
2. **tréninkový mechanismus** — jak to do modelu dostaneme,
3. **eval a obrana** — jak poznáme, že to funguje a kdy to selhává.

To je přesně místo, kde se filozofie mění v engineering. Askell je zajímavá hlavně v bodě 1, ale význam má proto, že bod 1 ovlivňuje body 2 a 3.

### 8. Kde být skeptický

- Firemní texty někdy mluví o „values“ příliš hladce; v praxi jde často o mix safety policy, právního rizika, PR a skutečné etické snahy.
- „Transparentnost“ je relativní: veřejně vidíme principy, ale ne všechna interní dolaďování a systémové vrstvy.
- Demokratizace konstituce je zatím experiment, ne stabilní mechanismus. [6]
- Víc explicitních pravidel neznamená automaticky méně ideologie; někdy to jen činí ideologii viditelnější.

---

Viz také `sources.md`.
