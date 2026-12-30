<body>
    <div id="splash" onclick="this.style.display='none'">
        <img id="intro-logo" src="wstep.png" alt="Star Studio" onerror="document.getElementById('splash').style.display='none'">
    </div>

    <div id="s-title" class="screen">
        <h1>THE STORY</h1>
        <p>Planet 009 — Beneath the dying red glare of Betelgeuse...</p>
        <div class="stack">
            <button class="btn" onclick="go('s-title','s-pron')">NEW GAME</button>
            <button class="btn" onclick="loadTitle()">LOAD SAVED SCENE</button>
            <button class="btn" id="end-btn" onclick="openEnds()">ENDINGS (0 / 7)</button>
        </div>
    </div>

    <div id="s-ends" class="screen hidden">
        <h2>DISCOVERED ENDINGS</h2>
        <p>Every choice on Planet 009 leaves a permanent mark.</p>
        <div id="end-list" class="end-list"></div>
        <button class="btn" onclick="go('s-ends','s-title')">BACK TO MENU</button>
    </div>

    <div id="s-pron" class="screen hidden">
        <h2>CHOOSE YOUR PRONOUNS</h2>
        <p>Your identity will be remembered throughout the story.</p>
        <div class="stack">
            <button class="btn" onclick="setPron('he')">He / Him</button>
            <button class="btn" onclick="setPron('she')">She / Her</button>
            <button class="btn" onclick="setPron('they')">They / Them</button>
        </div>
    </div>
    <div id="s-name" class="screen hidden">
        <h2>WHAT IS YOUR NAME (Y/N)?</h2>
        <p>Enter your name before arriving on Planet 009.</p>
        <div class="stack">
            <input type="text" id="p-name" placeholder="Enter your name..." maxlength="20" autocomplete="off">
            <button class="btn" onclick="setName()">CONFIRM</button>
        </div>
    </div>

    <div id="s-race" class="screen hidden">
        <h2>CHOOSE YOUR RACE</h2>
        <p>Population: 100 Quadrillion. Choose carefully.</p>
        <div class="stack">
            <button class="btn" onclick="setRace('Star')">Star (Wish-granter / Outcast)</button>
            <button class="btn" onclick="setRace('Moon')">Moon (Water control / Commoner)</button>
            <button class="btn" onclick="setRace('Sun')">Sun (Fire control / Nobility)</button>
            <button class="btn-lock" disabled>Black Hole (LOCKED — Royal 0.0002%)</button>
        </div>
    </div>

    <div id="game" class="hidden">
        <div id="hud">
            <span id="h-day">DAY 1</span>
            <span id="h-loc">RUINS</span>
            <span id="h-race">RACE: STAR</span>
            <span id="h-en">ENERGY: 100%</span>
            <div>
                <button class="hud-b" id="sfx-btn" onclick="toggleVoice()">SFX: ON</button>
                <button class="hud-b" onclick="save()">SAVE</button>
                <button class="hud-b" onclick="load()">LOAD</button>
            </div>
        </div>
        <div id="bg-layer"></div>
        <div id="dark" class="hidden"></div>
        <div id="danger-vignette" class="hidden"></div>
        <div id="walk-fade"></div>
        <div id="char" class="hidden">
            <svg id="svg-star" viewBox="0 0 300 450" class="char-svg hidden">
                <path d="M120,75 Q60,30 45,70 Q85,85 120,85 Z" fill="#fff3b0" opacity="0.85"/><path d="M180,75 Q240,30 255,70 Q215,85 180,85 Z" fill="#fff3b0" opacity="0.85"/>
                <path d="M115,165 Q20,110 15,190 Q70,210 115,195 Z" fill="#ffe066" opacity="0.9"/><path d="M185,165 Q280,110 285,190 Q230,210 185,195 Z" fill="#ffe066" opacity="0.9"/>
                <path d="M120,260 Q45,250 40,300 Q85,305 120,285 Z" fill="#fff3b0" opacity="0.85"/><path d="M180,260 Q255,250 260,300 Q215,305 180,285 Z" fill="#fff3b0" opacity="0.85"/>
                <path d="M125,380 Q75,375 70,410 Q105,410 125,395 Z" fill="#fff3b0" opacity="0.85"/><path d="M175,380 Q225,375 230,410 Q195,410 175,395 Z" fill="#fff3b0" opacity="0.85"/>
                <path d="M165,270 Q245,290 235,220 Q225,190 250,180" fill="none" stroke="#111" stroke-width="8" stroke-linecap="round"/>
                <path d="M135,65 Q115,25 95,20" fill="none" stroke="#111" stroke-width="4"/><circle cx="95" cy="20" r="8" fill="#ffd700"/>
                <path d="M165,65 Q185,25 205,20" fill="none" stroke="#111" stroke-width="4"/><circle cx="205" cy="20" r="8" fill="#ffd700"/>
                <ellipse cx="150" cy="110" rx="45" ry="55" fill="#d90429"/><circle cx="150" cy="95" r="32" fill="#ffe5d9"/>
                <polygon points="120,135 180,135 195,310 105,310" fill="#1a1a1a"/><polygon points="130,190 170,190 175,260 125,260" fill="#f8f9fa"/>
                <rect x="130" y="310" width="14" height="100" fill="#ffe5d9"/><rect x="156" y="310" width="14" height="100" fill="#ffe5d9"/>
            </svg>
            <svg id="svg-sunny" viewBox="0 0 300 450" class="char-svg hidden">
                <circle cx="150" cy="160" r="115" fill="#ff4500" opacity="0.3"/>
                <polygon points="150,25 162,65 200,50 175,85 215,105 170,115 150,150 130,115 85,105 125,85 100,50 138,65" fill="#ff9e00"/>
                <circle cx="150" cy="125" r="30" fill="#ffe5d9"/><circle cx="140" cy="122" r="4" fill="#d90429"/><circle cx="160" cy="122" r="4" fill="#d90429"/>
                <polygon points="115,160 185,160 205,325 95,325" fill="#800000" stroke="#ffb703" stroke-width="3"/>
                <rect x="128" y="325" width="15" height="85" fill="#ffe5d9"/><rect x="157" y="325" width="15" height="85" fill="#ffe5d9"/>
            </svg>
            <svg id="svg-lyra" viewBox="0 0 300 450" class="char-svg hidden">
                <path d="M105,95 Q150,40 195,95 L205,230 L95,230 Z" fill="#1d3557"/><circle cx="150" cy="105" r="30" fill="#f1faee"/>
                <path d="M138,62 A14,14 0 1,0 162,62 A10,10 0 1,1 138,62" fill="#a8dadc"/>
                <polygon points="115,140 185,140 200,320 100,320" fill="#2b2d42"/><rect x="130" y="320" width="14" height="95" fill="#f1faee"/><rect x="156" y="320" width="14" height="95" fill="#f1faee"/>
            </svg>
            <svg id="svg-kael" viewBox="0 0 300 450" class="char-svg hidden">
                <ellipse cx="150" cy="105" rx="42" ry="50" fill="#ffb703"/>
                <path d="M138,60 L125,25" stroke="#222" stroke-width="4"/><circle cx="125" cy="25" r="6" fill="#ffd166"/>
                <path d="M162,60 L175,25" stroke="#222" stroke-width="4"/><circle cx="175" cy="25" r="6" fill="#ffd166"/>
                <circle cx="150" cy="105" r="30" fill="#ffe5d9"/><polygon points="112,140 188,140 198,325 102,325" fill="#3d405b"/>
                <rect x="128" y="325" width="15" height="95" fill="#ffe5d9"/><rect x="157" y="325" width="15" height="95" fill="#ffe5d9"/>
            </svg>
            <svg id="svg-mira" viewBox="0 0 300 450" class="char-svg hidden">
                <circle cx="150" cy="155" r="26" fill="#f1faee"/><path d="M122,150 Q150,115 178,150 L185,235 L115,235 Z" fill="#457b9d"/>
                <polygon points="124,185 176,185 188,330 112,330" fill="#a8dadc"/><rect x="132" y="330" width="12" height="80" fill="#f1faee"/><rect x="156" y="330" width="12" height="80" fill="#f1faee"/>
            </svg>
        </div>
        <img id="char-img" src="" alt="" class="hidden">

        <div id="box" onclick="advanceDialogue(event)">
            <div id="spk"></div>
            <p id="txt"></p>
            <div id="next-hint" class="hidden">Click box to continue ▼</div>
            <div id="chc"></div>
        </div>

        <div id="mini" class="hidden">
            <div style="color:#ff3333;font-weight:bold;font-size:1.1rem">CLICK THE LARGE GREY ORBS TO KEEP YOUR STRENGTH!</div>
            <div id="m-stat" style="color:#fff;margin-top:8px">Time: 10s | Strength: 0 / 12</div>
            <div id="arena"></div>
        </div>
    </div>

    <script>
        const LOCATIONS = {
            ruins: '<svg viewBox="0 0 920 640" preserveAspectRatio="xMidYMid slice"><defs><linearGradient id="sky" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#380005"/><stop offset="55%" stop-color="#8a0314"/><stop offset="100%" stop-color="#1a0003"/></linearGradient></defs><rect width="920" height="640" fill="url(#sky)"/><circle cx="760" cy="130" r="115" fill="#ff5400" opacity="0.55"/><circle cx="110" cy="85" r="22" fill="#e0e0e0" opacity="0.85"/><circle cx="175" cy="60" r="10" fill="#ccc" opacity="0.7"/><circle cx="230" cy="110" r="16" fill="#f5d0c5" opacity="0.8"/><circle cx="310" cy="70" r="8" fill="#fff" opacity="0.6"/><circle cx="420" cy="95" r="28" fill="#d8e2dc" opacity="0.75"/><circle cx="495" cy="55" r="12" fill="#ffe5d9" opacity="0.8"/><circle cx="570" cy="115" r="19" fill="#cad2c5" opacity="0.75"/><circle cx="640" cy="75" r="9" fill="#fff" opacity="0.65"/><circle cx="850" cy="90" r="14" fill="#f4acb7" opacity="0.8"/><g fill="#240004"><rect x="30" y="260" width="65" height="260"/><polygon points="115,520 115,310 135,335 155,300 185,345 185,520"/><rect x="210" y="210" width="80" height="310"/><polygon points="620,520 620,250 655,280 675,240 700,290 700,520"/><circle cx="660" cy="340" r="16" fill="#6e0210"/><rect x="730" y="230" width="75" height="290"/><rect x="820" y="290" width="85" height="230"/></g><g fill="#120002"><polygon points="0,520 0,360 40,390 85,375 85,520"/><polygon points="810,520 810,380 860,350 920,395 920,520"/><rect x="0" y="510" width="920" height="130" fill="#0d0001"/></g></svg>',
            sewers: '<svg viewBox="0 0 920 640" preserveAspectRatio="xMidYMid slice"><rect width="920" height="640" fill="#070a09"/><path d="M80,640 L80,260 Q460,40 840,260 L840,640 Z" fill="#111916" stroke="#1f2e29" stroke-width="10"/><rect x="0" y="470" width="920" height="170" fill="#0b1f1a"/><ellipse cx="460" cy="500" rx="430" ry="22" fill="#14362d" opacity="0.8"/><g stroke="#2c3b36" stroke-width="8"><line x1="210" y1="220" x2="210" y2="470"/><line x1="250" y1="200" x2="250" y2="470"/><line x1="290" y1="190" x2="290" y2="470"/><line x1="630" y1="190" x2="630" y2="470"/><line x1="670" y1="200" x2="670" y2="470"/><line x1="710" y1="220" x2="710" y2="470"/></g><circle cx="150" cy="300" r="6" fill="#ff9e00" opacity="0.7"/><circle cx="770" cy="300" r="6" fill="#ff9e00" opacity="0.7"/></svg>',
            bunker: '<svg viewBox="0 0 920 640" preserveAspectRatio="xMidYMid slice"><rect width="920" height="640" fill="#0b0908"/><rect x="70" y="120" width="780" height="420" fill="#171412" stroke="#332b26" stroke-width="10"/><rect x="130" y="210" width="160" height="110" fill="#261f1b"/><rect x="630" y="210" width="160" height="110" fill="#261f1b"/><circle cx="460" cy="150" r="14" fill="#ffb703" opacity="0.8"/><rect x="0" y="510" width="920" height="130" fill="#080605"/></svg>',
            observatory: '<svg viewBox="0 0 920 640" preserveAspectRatio="xMidYMid slice"><rect width="920" height="640" fill="#090612"/><path d="M120,640 L120,300 Q460,50 800,300 L800,640 Z" fill="#141026" stroke="#2b234d" stroke-width="8"/><polygon points="360,120 480,100 540,240 330,230" fill="#3a0412"/><circle cx="430" cy="160" r="18" fill="#d8e2dc" opacity="0.8"/><rect x="170" y="420" width="130" height="90" fill="#1f1a38"/><rect x="620" y="410" width="140" height="100" fill="#1f1a38"/><rect x="0" y="510" width="920" height="130" fill="#080510"/></svg>',
            wastes: '<svg viewBox="0 0 920 640" preserveAspectRatio="xMidYMid slice"><rect width="920" height="640" fill="#4a040c"/><circle cx="460" cy="180" r="170" fill="#ff4d00" opacity="0.4"/><polygon points="0,520 180,380 390,490 610,360 920,520" fill="#290207"/><rect x="0" y="510" width="920" height="130" fill="#170104"/></svg>',
            daisy_meadow: '<svg viewBox="0 0 920 640" preserveAspectRatio="xMidYMid slice"><defs><linearGradient id="healSky" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#1b4332"/><stop offset="50%" stop-color="#40916c"/><stop offset="100%" stop-color="#95d5b2"/></linearGradient><linearGradient id="greenEarth" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#2d6a4f"/><stop offset="100%" stop-color="#081c15"/></linearGradient></defs><rect width="920" height="640" fill="url(#healSky)"/><circle cx="140" cy="95" r="24" fill="#fff" opacity="0.75"/><circle cx="770" cy="115" r="32" fill="#ffe5d9" opacity="0.85"/><ellipse cx="460" cy="540" rx="560" ry="150" fill="url(#greenEarth)"/><path d="M90,510 Q80,475 70,455 M90,510 Q105,470 115,450 M240,520 Q230,480 220,460 M240,520 Q255,485 265,465 M690,515 Q680,475 670,455 M690,515 Q705,480 715,460 M820,505 Q810,470 800,450" stroke="#52b788" stroke-width="5" stroke-linecap="round" fill="none"/><g transform="translate(320, 445)"><path d="M0,75 Q-5,35 0,0" stroke="#40916c" stroke-width="6" fill="none"/><path d="M-1,45 Q-22,35 -26,22 Q-10,25 -1,40 Z" fill="#52b788"/><path d="M1,35 Q22,25 26,12 Q10,15 1,30 Z" fill="#52b788"/><ellipse cx="0" cy="-18" rx="6" ry="15" fill="#ffffff"/><ellipse cx="0" cy="18" rx="6" ry="15" fill="#ffffff"/><ellipse cx="-18" cy="0" rx="15" ry="6" fill="#ffffff"/><ellipse cx="18" cy="0" rx="15" ry="6" fill="#ffffff"/><ellipse cx="-13" cy="-13" rx="6" ry="14" transform="rotate(-45 -13 -13)" fill="#ffffff"/><ellipse cx="13" cy="-13" rx="6" ry="14" transform="rotate(45 13 -13)" fill="#ffffff"/><ellipse cx="-13" cy="13" rx="6" ry="14" transform="rotate(45 -13 13)" fill="#ffffff"/><ellipse cx="13" cy="13" rx="6" ry="14" transform="rotate(-45 13 13)" fill="#ffffff"/><circle cx="0" cy="0" r="9" fill="#ffd166" stroke="#f77f00" stroke-width="2"/></g></svg>'
        };

        const ENDS = [
            { id: "e1", t: "MAIN ENDING 1 — ASCENSION (DAY 2)", h: "Eat in the observatory, then shield Star from Sunny." },
            { id: "e2", t: "ENDING 2 — GENERAL OF THE SUN", h: "Expose Star to Sunny and sign the ZWS blood pact." },
            { id: "e3", t: "ENDING 3 — ASHES UNDER BETELGEUSE", h: "Freeze in terror during Sunny's attack." },
            { id: "e4", t: "MAIN ENDING 4 — THE DAISY", h: "March through the wastes without food and give Star the last water." },
            { id: "e5", t: "ENDING 5 — ETERNAL ECLIPSE", h: "March through the wastes without food and collapse together." },
            { id: "e6", t: "ENDING 6 — BLADE OF VENGEANCE", h: "Grab the blade after Star falls and click all 12 grey orbs." },
            { id: "e7", t: "ENDING 7 — THE GUILLOTINE", h: "Grab the blade after Star falls, but fail the grey orbs challenge." }
        ];
        const STORY = {
            start: {
                n: "Narrator", voice: "narrator", loc: "ruins", locName: "BURNING RUINS", walk: true,
                pages: [
                    "You open your eyes on Planet 009 beneath the suffocating crimson glare of Betelgeuse and nine silent moons. Intact skyscrapers stand beside smoking ruins.",
                    "Suddenly, quick footsteps echo through the red ash—and a 15-year-old girl steps directly in front of {name}, blocking the ruined avenue!",
                    "She has bright red hair, star-tipped antennae, a dark tail, and four pairs of pale wings folded along her temples, back, thighs, and feet."
                ],
                s: "star", img: "", d: false, sh: false,
                c: [
                    { t: "Step back cautiously: 'Who are you? Why are you blocking my way?'", nx: "s1" },
                    { t: "Look closely at the four pairs of wings on her body.", nx: "s1w" },
                    { t: "Ask why the sky is burning red and why buildings are collapsing.", nx: "s2" }
                ]
            },
            s1: {
                n: "Star", voice: "star", loc: "ruins", locName: "BURNING RUINS",
                pages: [
                    "The 15-year-old girl quickly grabs {name}'s sleeve and pulls you into the shadows behind a shattered concrete wall!",
                    "'Get down, {name}! Are you trying to get turned into ash by ZWS?! Stay low in the dark—call me Star!'"
                ],
                s: "star", img: "", d: true, sh: true,
                c: [
                    { t: "'What is ZWS? And who is attacking this city?'", nx: "s2" },
                    { t: "'Why do you have four pairs of wings, Star?'", nx: "s1w" },
                    { t: "'How do you already know my name?'", nx: "s1name" }
                ]
            },
            s1name: {
                n: "Star", voice: "star", loc: "ruins", locName: "BURNING RUINS",
                pages: [
                    "'Stars can sense the resonance of a newcomer's soul the moment they step onto Planet 009, {name}.'",
                    "'And right now, your soul is a beacon for every Sun patrol in this district!'"
                ],
                s: "star", img: "", d: true, sh: false,
                c: [{ t: "Ask her what ZWS is and who is leading the attack.", nx: "s2" }]
            },
            s1w: {
                n: "Star", voice: "star", loc: "ruins", locName: "BURNING RUINS",
                pages: [
                    "'These wings on my temples, back, thighs, and feet are a rare genetic disease—yet they're the only reason the Morning Sunset house didn't kill me at birth.'",
                    "'I threw away their filthy surname. Keep your voice down, {name}, before ZWS patrols hear us!'"
                ],
                s: "star", img: "", d: true, sh: false,
                c: [{ t: "Ask why the Morning Sunset family is destroying the city.", nx: "s2" }]
            },
            s2: {
                n: "Star", voice: "star", loc: "ruins", locName: "BURNING RUINS",
                pages: [
                    "'Here on Planet 009, adulthood begins at age 5—and anyone over 21 can never become a mage. My youngest sister, Sunny, just turned 5 today.'",
                    "'She immediately founded ZWS, the Eternal Sun Union. Out of 100 quadrillion inhabitants, a third are Suns, and she has begun wiping out every weaker race!'",
                    "'Only 1,000,000 of us are still alive. Even the royal Black Holes—that untouchable 0.0002%—won't help because time moves too slowly for them.'"
                ],
                s: "star", img: "", d: true, sh: false,
                c: [
                    { t: "'Can't you use your Star powers to stop Sunny?'", nx: "s3" },
                    { t: "'What about your older sister, Monny? Won't she stop Sunny?'", nx: "s2_monny" },
                    { t: "'Where can we hide right now, Star?'", nx: "sewer_entry" }
                ]
            },
            s2_monny: {
                n: "Star", voice: "star", loc: "ruins", locName: "BURNING RUINS",
                pages: [
                    "Star's expression darkens instantly: 'Monny? She's 22—past the mage limit—and she hates me just as much as Sunny and our parents do.'",
                    "'Monny cares only about her own Moon throne. She won't lift a finger to save us.'"
                ],
                s: "star", img: "", d: true, sh: false,
                c: [{ t: "Ask Star where you can both hide right now.", nx: "sewer_entry" }]
            },
            s3: {
                n: "Star", voice: "star", loc: "ruins", locName: "BURNING RUINS",
                pages: [
                    "'My power only works once a year on the Day of Falling Stars! Every race here depends on moon or sun cycles—and today is Sun Day!'",
                    "'Come on, {name}! Follow me down into the Dark Sewers—other survivors are hiding beneath the streets!'"
                ],
                s: "star", img: "", d: true, sh: false,
                c: [{ t: "Follow Star down the iron manhole into the Dark Sewers.", nx: "sewer_entry" }]
            },
            sewer_entry: {
                n: "Narrator", voice: "narrator", loc: "sewers", locName: "DARK SEWERS", walk: true,
                pages: [
                    "You and Star climb down the rusted ladder into the damp, echoing tunnels of the Dark Sewers. Lantern light flickers behind heavy iron grates ahead.",
                    "As soon as Star steps into the torchlight, dozens of hidden faces look up from the shadows—and voices call out in relief!"
                ],
                s: "star", img: "", d: true, sh: false,
                c: [
                    { t: "Walk forward with Star toward the group of survivors.", nx: "sewer_greeting" },
                    { t: "Search the dark side tunnel for supplies first.", nx: "sewer_search" }
                ]
            },
            sewer_search: {
                n: "Narrator", voice: "narrator", loc: "sewers", locName: "DARK SEWERS", walk: true,
                pages: [
                    "Behind a mossy stone pillar, you find a sealed emergency ration pack and clean water flasks.",
                    "You share them with Star before walking toward the survivors gathered around the lantern."
                ],
                s: "star", img: "", d: true, sh: false, en: 10,
                c: [{ t: "Approach the survivors with Star.", nx: "sewer_greeting" }]
            },
            sewer_greeting: {
                n: "Lyra (Moon Survivor)", voice: "lyra", loc: "sewers", locName: "DARK SEWERS",
                pages: [
                    "A young Moon woman with a glowing crescent on her forehead lowers her spear and sighs in huge relief:",
                    "'Thank goodness... it's Star! Hi, Star! When we heard footsteps on the ladder, we were sure it was a ZWS execution squad!'",
                    "Lyra smiles warmly at you: 'And you brought a survivor with you! Welcome down here, {name}. Any friend of Star is safe with us.'"
                ],
                s: "lyra", img: "", d: true, sh: false,
                c: [
                    { t: "Greet Lyra and walk deeper into the underground bunker.", nx: "bunker_mira" },
                    { t: "Ask Lyra why everyone down here trusts Star so much.", nx: "sewer_lyra_trust" }
                ]
            },
            sewer_lyra_trust: {
                n: "Lyra (Moon Survivor)", voice: "lyra", loc: "sewers", locName: "DARK SEWERS",
                pages: [
                    "'Everyone knows the Morning Sunset family treats Star like dirt, yet she's been smuggling food and medicine down to us Moons and outcast Stars for months!'",
                    "Star blushes slightly and looks away: 'Stop it, Lyra... I just did what anyone should do. Let's check on the children in the bunker.'"
                ],
                s: "lyra", img: "", d: true, sh: false,
                c: [{ t: "Walk with Star into the Underground Bunker.", nx: "bunker_mira" }]
            },
            bunker_mira: {
                n: "Mira (Moon Child)", voice: "mira", loc: "bunker", locName: "UNDERGROUND BUNKER", walk: true,
                pages: [
                    "Inside a reinforced concrete chamber behind the sewers, a small Moon girl runs up and hugs Star's knees: 'Hi, Star! You came back!'",
                    "Star kneels down and gently pats Mira's head: 'Of course I came back, Mira. Look—this is {name}. Stay close to Lyra, okay?'",
                    "Mira waves shyly at you: 'Hi, {name}! Please protect Star—she's the nicest person on Planet 009!'"
                ],
                s: "mira", img: "", d: true, sh: false,
                c: [
                    { t: "Promise Mira that you will protect Star no matter what.", nx: "sewer_kael" },
                    { t: "Walk over to the tall Star boy guarding the iron gate.", nx: "sewer_kael" }
                ]
            },
            sewer_kael: {
                n: "Kael (Star Outcast)", voice: "kael", loc: "bunker", locName: "UNDERGROUND BUNKER",
                pages: [
                    "A 17-year-old boy of the Star race with golden hair and star-tipped antennae steps forward and waves: 'Hey, Star! Good to see you're still in one piece!'",
                    "He nods toward {name}: 'Name's Kael. Unlike Star, I wasn't born with wings—just the usual curse of exploding if we ever grant a wish. Glad you made it off the surface, {name}.'",
                    "Suddenly, Kael freezes and presses his ear against the iron door: 'Wait... do you hear that? Heavy boots and ZWS flame-tanks right above us!'"
                ],
                s: "kael", img: "", d: true, sh: true,
                c: [
                    { t: "Help Kael and Lyra block the door while Star opens the northern hatch!", nx: "sewer_action" },
                    { t: "Ask Kael which way leads to the Moon Observatory.", nx: "sewer_action" }
                ]
            },
            sewer_action: {
                n: "Star", voice: "star", loc: "sewers", locName: "AMBUSH IN SEWERS!", run: true,
                pages: [
                    "BOOOOM! An explosion blasts the southern manhole cover off its hinges! Blinding jets of ZWS fire pour into the tunnel!",
                    "Lyra shouts: 'We'll seal the bunker door! Go, Star! Take {name} through the northern tunnel to the Moon Observatory—RUN!'",
                    "Star grabs {name}'s hand: 'Stay right behind me, {name}! RUN FOR YOUR LIFE!'"
                ],
                s: "star", img: "", d: false, sh: true,
                c: [{ t: "SPRINT through the burning sewer tunnels with Star!", nx: "shelter_choice" }]
            },
            shelter_choice: {
                n: "Star", voice: "star", loc: "ruins", locName: "NORTHERN EXIT", walk: true,
                pages: [
                    "We burst out of the northern grate into the crimson night, panting hard as smoke rises behind us.",
                    "Exhaustion weighs heavily on your limbs, {name}. Where do we go now?"
                ],
                s: "star", img: "", d: true, sh: false,
                c: [
                    { t: "Slip into the darkened Moon Observatory for rations (Restores energy).", nx: "s5", en: -15 },
                    { t: "March nonstop across the open Scorched Wastes (Drains energy).", nx: "w1", en: -65 }
                ]
            },
            s5: {
                n: "Star", voice: "star", loc: "observatory", locName: "MOON OBSERVATORY", walk: true,
                pages: [
                    "Inside the cracked lunar observatory, we uncover sealed water flasks and dried rations. As we eat quietly in the dark, Star touches the top of her skull.",
                    "'Stars are bred like animals to grant one wish a year—and when we do, our bodies explode in agony until we rot, mold away, and are reborn.'",
                    "'I've never granted a wish, yet whenever I missed a speck of dust while cleaning, Star's Parents, Monny, or Sunny drove a fork straight into my head.'",
                    "'Because my wings heal me in seconds, I couldn't even die. They just stood there smiling and ordered me to scrub my own blood off the floor.'"
                ],
                s: "star", img: "", d: true, sh: false, en: 15,
                c: [
                    { t: "Comfort Star and ask if there is any way to escape that curse.", nx: "s6" },
                    { t: "Ask why she never tried to run away from Planet 009.", nx: "s5_stay" }
                ]
            },
            s5_stay: {
                n: "Star", voice: "star", loc: "observatory", locName: "MOON OBSERVATORY",
                pages: [
                    "'Because if I fled Planet 009, Sunny and Monny would take their anger out on innocent Moons and Stars like Lyra, Kael, and little Mira.'",
                    "'I stayed so they'd hurt me instead of them...'"
                ],
                s: "star", img: "", d: true, sh: false,
                c: [{ t: "Ask if there is any forbidden way for a Star to become strong enough to fight back.", nx: "s6" }]
            },
            s6: {
                n: "Star", voice: "star", loc: "observatory", locName: "MOON OBSERVATORY",
                pages: [
                    "'There is a forbidden path—ten brutal conditions of betrayal, pain, and madness that allow a Star to ascend into a Black Hole by severing their antennae and tail.'",
                    "'I've already suffered almost every single one... [TIP: Click SAVE at the top now!]'"
                ],
                s: "star", img: "", d: true, sh: false,
                c: [{ t: "A blinding roar of fire shatters the observatory doors!", nx: "sun1" }]
            },
            w1: {
                n: "Narrator", voice: "narrator", loc: "wastes", locName: "SCORCHED WASTES", walk: true,
                pages: [
                    "Walking far away from the cover of the buildings, the choking red dust of the wastes drains your last reserves.",
                    "Both you and Star collapse behind a jagged boulder as starvation sets in..."
                ],
                s: "star", img: "", d: false, sh: true,
                c: [
                    { t: "Give Star the final drop of water and push her toward safety.", nx: "e4" },
                    { t: "Close your eyes together in the freezing dust.", nx: "e5" }
                ]
            },
            sun1: {
                n: "Sunny (ZWS Leader)", voice: "sunny", loc: "observatory", locName: "BURNING OBSERVATORY", run: true,
                pages: [
                    "Blazing fire illuminates the shattered dome as 5-year-old Sunny steps forward, flanked by Sun executioners!",
                    "'Found you, little winged cleaner! Nowhere left to run! And you brought a stray {race} named {name}. Kneel before ZWS—or turn to ash!'"
                ],
                s: "sunny", img: "", d: false, sh: true,
                c: [
                    { t: "Throw yourself in front of Star to shield her from Sunny's flame!", nx: "e1" },
                    { t: "Step aside, expose Star to Sunny, and offer to negotiate a pact!", nx: "pact_talk_1" },
                    { t: "Stand paralyzed in terror as the flames roar toward you both.", nx: "e3" },
                    { t: "Watch Star fall, grab a fallen blade, and lunge at Sunny!", nx: "MINI" }
                ]
            },
            pact_talk_1: {
                n: "Sunny (ZWS Leader)", voice: "sunny", loc: "observatory", locName: "ALTAR OF FLAME",
                pages: [
                    "You push Star out of the shadows into the blinding glare of Sunny's executioners! Chains of fire snap tightly around Star's four pairs of wings.",
                    "Sunny tilts her head, flames dancing in her eyes: 'Oh? A {race} with survival instincts! Speak quickly, {name}—why shouldn't I burn you right alongside this winged freak?'",
                    "Star stares at you from her knees, her voice trembling: '{name}... what are you doing...?'"
                ],
                s: "sunny", img: "", d: false, sh: false,
                c: [
                    { t: "'I know where 40 Moons and Stars—Lyra, Kael, and Mira—are hiding in the bunker!'", nx: "pact_talk_2" },
                    { t: "'Make me a General of ZWS, and I will serve the Eternal Sun Union!'", nx: "pact_talk_2" },
                    { t: "Wait—I can't betray Star! Grab a fallen blade and attack Sunny!", nx: "MINI" }
                ]
            },
            pact_talk_2: {
                n: "Sunny (ZWS Leader)", voice: "sunny", loc: "observatory", locName: "ALTAR OF FLAME",
                pages: [
                    "Sunny grins wickedly and snaps her fingers. A floating parchment of black ash and molten gold appears between you!",
                    "'Forty hidden rats AND the Morning Sunset family's biggest disgrace delivered on a silver platter! I like you, {name}.'",
                    "'Press your bleeding thumb to the ZWS Blood Pact. Once signed, you command my vanguard—and Star becomes my personal prisoner again!'"
                ],
                s: "sunny", img: "", d: false, sh: false,
                c: [
                    { t: "Sign the ZWS Blood Pact in blood and seal Star's fate.", nx: "e2" },
                    { t: "Ask Sunny what she plans to do to Star after the pact is signed.", nx: "pact_talk_3" },
                    { t: "Tear the burning parchment apart and lunge at Sunny with a blade!", nx: "MINI" }
                ]
            },
            pact_talk_3: {
                n: "Sunny (ZWS Leader)", voice: "sunny", loc: "observatory", locName: "ALTAR OF FLAME",
                pages: [
                    "Sunny laughs cheerfully: 'Why, put her back to scrubbing floors with a fork in her skull, of course! Unless she grants me a wish and explodes!'",
                    "Star closes her eyes as a single tear falls onto the scorched stone: 'Do whatever you want, Sunny... just leave {name} alive...'",
                    "Sunny taps her foot impatiently: 'Well, {name}? Sign the Blood Pact right now—or join her in the ashes!'"
                ],
                s: "sunny", img: "", d: false, sh: false,
                c: [
                    { t: "Press your thumb onto the burning parchment and sign the ZWS Blood Pact.", nx: "e2" },
                    { t: "Refuse at the last second—grab a fallen blade and attack Sunny!", nx: "MINI" }
                ]
            },
            e1: {
                n: "MAIN ENDING 1 — ASCENSION", voice: "narrator", loc: "observatory", locName: "ASCENSION",
                pages: [
                    "You throw yourself into the path of Sunny's searing blast! Watching you fall triggers the final fracture in Star's soul.",
                    "Star ascends into a terrifying Black Hole, obliterates the ZWS legion, and pulls you back from the brink of death! [DAY 2 UNLOCKED]"
                ],
                s: "star", img: "", d: false, sh: true,
                c: [
                    { t: "Proceed to DAY 2", nx: "day2" },
                    { t: "LOAD SAVED SCENE to explore other endings", nx: "LOAD" }
                ]
            },
            e2: {
                n: "ENDING 2 — GENERAL OF THE SUN", voice: "narrator", loc: "observatory", locName: "ZWS GENERAL",
                pages: [
                    "You press your bleeding thumb onto the burning parchment. The ZWS brand sears into your skin as Sunny's troops march toward the underground bunker you betrayed.",
                    "Standing over Star's chained body, you rise as a feared General of the Eternal Sun Union."
                ],
                s: "sunny", img: "", d: false, sh: false,
                c: [
                    { t: "LOAD SAVED SCENE", nx: "LOAD" },
                    { t: "Restart from beginning", nx: "start" }
                ]
            },
            e3: {
                n: "ENDING 3 — ASHES UNDER BETELGEUSE", voice: "narrator", loc: "observatory", locName: "ASHES",
                pages: [
                    "Frozen in fear, neither you nor Star escapes the roaring inferno. Sunny's flames consume you both in seconds."
                ],
                s: "sunny", img: "", d: false, sh: true,
                c: [
                    { t: "LOAD SAVED SCENE", nx: "LOAD" },
                    { t: "Restart from beginning", nx: "start" }
                ]
            },
            e4: {
                n: "MAIN ENDING 4 — THE DAISY", voice: "narrator", loc: "daisy_meadow", locName: "HEALED PLANET 009", walk: true,
                pages: [
                    "You die of starvation so Star can survive. Shattered by your death, Star ascends into a Black Hole, ends ZWS, and restores peace to Planet 009.",
                    "You are reborn as a small white daisy on green earth—watching a healed world while Star tenderly waters you every morning."
                ],
                s: "star", img: "", d: false, sh: false,
                c: [
                    { t: "LOAD SAVED SCENE", nx: "LOAD" },
                    { t: "Restart from beginning", nx: "start" }
                ]
            },
            e5: {
                n: "ENDING 5 — ETERNAL ECLIPSE", voice: "narrator", loc: "wastes", locName: "ECLIPSE",
                pages: [
                    "Starvation claims both you and Star in the silent wastes. With nobody left to oppose her, Sunny and ZWS wipe out every remaining race on Planet 009."
                ],
                s: "", img: "", d: true, sh: false,
                c: [
                    { t: "LOAD SAVED SCENE", nx: "LOAD" },
                    { t: "Restart from beginning", nx: "start" }
                ]
            },
            e6: {
                n: "ENDING 6 — BLADE OF VENGEANCE", voice: "narrator", loc: "observatory", locName: "VENGEANCE",
                pages: [
                    "Star collapses before your eyes, but you refuse to lose your strength! Driven by pure fury, you strike Sunny down with your knife, shattering ZWS forever."
                ],
                s: "", img: "", d: false, sh: true,
                c: [
                    { t: "LOAD SAVED SCENE", nx: "LOAD" },
                    { t: "Restart from beginning", nx: "start" }
                ]
            },
            e7: {
                n: "ENDING 7 — THE GUILLOTINE", voice: "narrator", loc: "observatory", locName: "EXECUTION",
                pages: [
                    "Your strength gives out mid-lunge. Sunny's guards pin you down, drag you to the execution block, and behead you before the cheering ZWS soldiers."
                ],
                s: "sunny", img: "", d: false, sh: true,
                c: [
                    { t: "LOAD SAVED SCENE", nx: "LOAD" },
                    { t: "Restart from beginning", nx: "start" }
                ]
            },
            day2: {
                n: "DAY 2 — THE NEW WORLD", voice: "narrator", loc: "ruins", locName: "DAY 2", walk: true,
                pages: [
                    "Day 2 begins, {name}. Star now wields the limitless gravity of a Black Hole, while 22-year-old Monny—the High Moon—still watches from the shadows..."
                ],
                s: "star", img: "", d: false, sh: false,
                c: [{ t: "Back to Day 1 Start", nx: "start" }]
            }
        };
        let pName = localStorage.getItem("ts_n") || "Guest";
        let pRace = localStorage.getItem("ts_r") || "Star";
        let pPron = JSON.parse(localStorage.getItem("ts_p") || '{"they":"they","them":"them","their":"their","are":"are"}');
        let unEnds = JSON.parse(localStorage.getItem("ts_e") || "[]");
        let en = 100, cur = "start", day = "DAY 1", tInt;
        let pageIdx = 0, isTyping = false, currentFullText = "";
        let audioCtx = null, sfxEnabled = true;

        function toggleVoice() {
            sfxEnabled = !sfxEnabled;
            document.getElementById("sfx-btn").innerText = sfxEnabled ? "SFX: ON" : "SFX: OFF";
        }

        function playVoiceBlip(voiceType) {
            if (!sfxEnabled) return;
            try {
                if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (audioCtx.state === "suspended") audioCtx.resume();
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                const pitchMap = { star: 520, sunny: 680, lyra: 460, kael: 310, mira: 610, narrator: 230 };
                const baseFreq = pitchMap[voiceType] || 360;
                osc.type = voiceType === "sunny" ? "sawtooth" : (voiceType === "narrator" ? "triangle" : "sine");
                osc.frequency.setValueAtTime(baseFreq + (Math.random() * 85 - 40), audioCtx.currentTime);
                gain.gain.setValueAtTime(0.055, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.045);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start();
                osc.stop(audioCtx.currentTime + 0.045);
            } catch (e) {}
        }

        window.addEventListener("DOMContentLoaded", function() {
            updEnds();
            const inp = document.getElementById("p-name");
            if (inp) inp.addEventListener("keypress", function(e) { if (e.key === "Enter") setName(); });
        });

        function go(a, b) { document.getElementById(a).classList.add("hidden"); document.getElementById(b).classList.remove("hidden"); }
        function setPron(c) { pPron = c === "he" ? { they: "he", them: "him", their: "his", are: "is" } : c === "she" ? { they: "she", them: "her", their: "her", are: "is" } : { they: "they", them: "them", their: "their", are: "are" }; localStorage.setItem("ts_p", JSON.stringify(pPron)); go("s-pron", "s-name"); }
        function setName() { pName = document.getElementById("p-name").value.trim() || "Guest"; localStorage.setItem("ts_n", pName); go("s-name", "s-race"); }
        function setRace(r) { pRace = r; localStorage.setItem("ts_r", pRace); document.getElementById("h-race").innerText = "RACE: " + pRace.toUpperCase(); go("s-race", "game"); en = 100; day = "DAY 1"; updHud(); scene("start"); }
        function updHud() { document.getElementById("h-en").innerText = "ENERGY: " + en + "%"; document.getElementById("h-day").innerText = day; }
        function updEnds() { const btn = document.getElementById("end-btn"); if (btn) btn.innerText = "ENDINGS (" + unEnds.length + " / 7)"; }

        function openEnds() {
            const l = document.getElementById("end-list"); l.innerHTML = "";
            ENDS.forEach(function(x) {
                const ok = unEnds.includes(x.id);
                const card = document.createElement("div"); card.className = ok ? "end-card ok" : "end-card";
                const title = document.createElement("div"); title.className = "end-t"; title.innerText = ok ? "✓ " + x.t : "🔒 ??? (LOCKED)";
                const desc = document.createElement("div"); desc.className = "end-d"; desc.innerText = ok ? x.h : "Hint: " + x.h;
                card.appendChild(title); card.appendChild(desc); l.appendChild(card);
            });
            go("s-title", "s-ends");
        }

        function save() { localStorage.setItem("ts_save", JSON.stringify({ cur: cur, en: en, day: day, pName: pName, pRace: pRace, pPron: pPron })); alert("Scene saved!"); }
        function load() {
            const raw = localStorage.getItem("ts_save"); if (!raw) return alert("No saved scene yet!");
            const d = JSON.parse(raw); en = d.en; day = d.day; pName = d.pName; pRace = d.pRace; pPron = d.pPron;
            document.getElementById("h-race").innerText = "RACE: " + pRace.toUpperCase(); updHud(); scene(d.cur);
        }
        function loadTitle() { if (!localStorage.getItem("ts_save")) return alert("Start NEW GAME first!"); go("s-title", "game"); load(); }
        function fmt(t) { return t.replace(/{name}/g, pName).replace(/{race}/g, pRace).replace(/{they}/g, pPron.they).replace(/{them}/g, pPron.them).replace(/{their}/g, pPron.their).replace(/{are}/g, pPron.are); }
        function triggerWalkEffect() {
            const wf = document.getElementById("walk-fade");
            const bg = document.getElementById("bg-layer");
            wf.classList.add("active");
            bg.classList.remove("walk-bob");
            void bg.offsetWidth;
            bg.classList.add("walk-bob");
            setTimeout(function() { wf.classList.remove("active"); }, 320);
        }

        function scene(id) {
            if (id === "LOAD") return load();
            if (id === "MINI") return miniGame();
            if (id.startsWith("e") && !unEnds.includes(id)) { unEnds.push(id); localStorage.setItem("ts_e", JSON.stringify(unEnds)); updEnds(); }

            cur = id;
            pageIdx = 0;
            if (id === "day2") day = "DAY 2";
            if (id === "start") { day = "DAY 1"; en = 100; }

            const sc = STORY[id];
            if (sc.en) en = Math.max(0, Math.min(100, en + sc.en));
            updHud();

            if (sc.walk) triggerWalkEffect();

            document.getElementById("h-loc").innerText = sc.locName || "PLANET 009";
            document.getElementById("bg-layer").innerHTML = LOCATIONS[sc.loc] || LOCATIONS.ruins;

            const g = document.getElementById("game");
            g.classList.remove("shake");
            g.classList.toggle("escape-run", !!sc.run);
            document.getElementById("danger-vignette").classList.toggle("hidden", !sc.run);

            if (sc.sh) { void g.offsetWidth; g.classList.add("shake"); }

            document.getElementById("spk").innerText = fmt(sc.n);
            document.getElementById("dark").classList.toggle("hidden", !sc.d);

            const ch = document.getElementById("char"), cImg = document.getElementById("char-img");
            const svgs = ["svg-star", "svg-sunny", "svg-lyra", "svg-kael", "svg-mira"];
            svgs.forEach(function(sId) { document.getElementById(sId).classList.add("hidden"); });

            if (sc.img) { cImg.src = sc.img; cImg.classList.remove("hidden"); ch.classList.add("hidden"); }
            else if (sc.s && document.getElementById("svg-" + sc.s)) {
                ch.classList.remove("hidden");
                document.getElementById("svg-" + sc.s).classList.remove("hidden");
                cImg.classList.add("hidden");
            } else { ch.classList.add("hidden"); cImg.classList.add("hidden"); }

            renderPage();
        }

        function renderPage() {
            const sc = STORY[cur];
            const box = document.getElementById("chc");
            const hint = document.getElementById("next-hint");
            const el = document.getElementById("txt");
            box.innerHTML = "";
            hint.classList.add("hidden");
            clearInterval(tInt);

            currentFullText = fmt(sc.pages[pageIdx]);
            el.innerText = "";
            isTyping = true;
            let i = 0;

            tInt = setInterval(function() {
                const ch = currentFullText.charAt(i);
                el.innerText += ch;
                if (i % 2 === 0 && ch !== " ") playVoiceBlip(sc.voice || "narrator");
                i++;
                if (i >= currentFullText.length) finishTyping();
            }, 22);
        }

        function finishTyping() {
            clearInterval(tInt);
            isTyping = false;
            document.getElementById("txt").innerText = currentFullText;
            const sc = STORY[cur];
            if (pageIdx < sc.pages.length - 1) {
                document.getElementById("next-hint").classList.remove("hidden");
            } else {
                const box = document.getElementById("chc");
                box.innerHTML = "";
                sc.c.forEach(function(o) {
                    const b = document.createElement("button");
                    b.className = "c-btn";
                    b.innerText = "> " + fmt(o.t);
                    b.onclick = function(e) {
                        e.stopPropagation();
                        if (o.en) { en = Math.max(0, Math.min(100, en + o.en)); updHud(); }
                        scene(o.nx);
                    };
                    box.appendChild(b);
                });
            }
        }

        function advanceDialogue(e) {
            if (e && e.target && e.target.classList.contains("c-btn")) return;
            if (isTyping) { finishTyping(); return; }
            const sc = STORY[cur];
            if (sc && pageIdx < sc.pages.length - 1) { pageIdx++; renderPage(); }
        }

        function miniGame() {
            const m = document.getElementById("mini"), ar = document.getElementById("arena"), st = document.getElementById("m-stat");
            m.classList.remove("hidden"); ar.innerHTML = "";
            let sc = 0, tm = 10; st.innerText = "Time: 10s | Strength: 0 / 12";
            const sp = function() {
                if (sc >= 12 || tm <= 0) return;
                const o = document.createElement("div"); o.className = "orb";
                o.style.left = Math.max(5, Math.floor(Math.random() * (ar.clientWidth - 75))) + "px";
                o.style.top = Math.max(5, Math.floor(Math.random() * (ar.clientHeight - 75))) + "px";
                o.onclick = function() {
                    sc++; o.remove(); st.innerText = "Time: " + tm + "s | Strength: " + sc + " / 12";
                    if (sc >= 12) { clearInterval(cd); clearInterval(si); m.classList.add("hidden"); scene("e6"); } else sp();
                };
                ar.appendChild(o); setTimeout(function() { if (o.parentNode) o.remove(); }, 1400);
            };
            sp(); const si = setInterval(sp, 650);
            const cd = setInterval(function() {
                tm--; st.innerText = "Time: " + tm + "s | Strength: " + sc + " / 12";
                if (tm <= 0) { clearInterval(cd); clearInterval(si); m.classList.add("hidden"); scene(sc >= 12 ? "e6" : "e7"); }
            }, 1000);
        }
    </script>
</body>
</html>
