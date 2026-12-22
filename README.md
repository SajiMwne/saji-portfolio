<!DOCTYPE html>
<html lang="en-GB">
<head>
<meta charset="utf-8">
<title>Saji Johnson</title>
<meta name="claude:search" content="Personal portfolio website of Saji Johnson, a second-year software engineering student at the University of Greenwich. An illustrated desk at night links to projects in Python, Racket, algorithms and facial recognition, followed by compilers, studies, skills and contact links. Deep petrol and tomato look.">
<meta name="viewport" content="width=device-width,initial-scale=1">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;500;600&family=Gabarito:wght@500;700&display=swap">
<style>
/* A coffee-side desk at night: petrol room, wooden desk, tomato accent. Dark in both themes. */
:root{color-scheme:dark;--bg:#0f262c;--wall:#173a42;--desk:#8a4a2e;--ink:#fff0dc;--soft:#bcd0cf;--coral:#ff7d5c;--mint:#8fd3e8;--line:#2d535b}
*{box-sizing:border-box;min-width:0}
html{scroll-behavior:smooth;scroll-padding-top:20px}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.6 Figtree,system-ui,sans-serif;overflow-x:clip}
h1,h2,h3{font-family:Gabarito,Figtree,sans-serif;font-weight:700;line-height:1.08;margin:0;text-wrap:balance}
h2{font-size:clamp(32px,4.4vw,46px)}h3{font-size:25px}
p{margin:0;max-width:62ch}a{color:inherit}
a:focus-visible{outline:3px solid var(--mint);outline-offset:4px;border-radius:6px}
.band{padding:clamp(56px,8vw,104px) max(5vw,18px)}
.in{max-width:1180px;margin:auto}
.soft{color:var(--soft)}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<style>
.hero{background:var(--wall);padding:0 max(5vw,18px);overflow:clip}
nav{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:0 24px;padding-block:14px}
nav a{display:inline-flex;align-items:center;min-height:44px;text-decoration:none;font-weight:500}
nav a:hover{color:var(--coral)}
nav .me{font:700 22px Gabarito,sans-serif}
nav div{display:flex;gap:22px}
.top{display:grid;grid-template-columns:minmax(0,5fr) minmax(0,7fr);gap:28px;align-items:end}
.say{align-self:start;padding-top:clamp(8px,1.5vw,20px);position:relative;z-index:1}
h1{font-size:clamp(38px,5vw,52px)}
.say p{margin-top:20px;font-size:18px}
.go{display:inline-flex;align-items:center;min-height:48px;margin-top:26px;padding:0 24px;border-radius:99px;background:var(--coral);color:#2b0f0a;font-weight:600;text-decoration:none}
.go:hover{background:#ff9a80}
.desk{display:block;width:100%;height:auto;overflow:visible}
.desk text{font:600 22px Figtree,sans-serif;fill:var(--ink);text-anchor:middle}
.desk a{cursor:pointer}
.desk a .lift{transition:transform .25s}
.desk a:hover .lift,.desk a:focus-visible .lift{transform:translateY(-7px)}
.desk a:hover text{fill:var(--mint)}
.scan{animation:scan 4s ease-in-out infinite alternate}
@keyframes scan{to{transform:translateY(96px)}}
.steam{animation:steam 4s ease-in-out infinite alternate}
@keyframes steam{to{transform:translateY(-8px);opacity:.35}}
@media(max-width:760px){.top{grid-template-columns:minmax(0,1fr)}.say{padding-top:18px}}
@media(max-width:420px){nav div{gap:18px}}
</style>
<header class="hero"><div class="in">
<nav aria-label="Main"><a class="me" href="#top">Saji</a><div><a href="#projects">Projects</a><a href="#studies">Studies</a><a href="#contact">Contact</a></div></nav>
<div class="top" id="top">
<div class="say">
<h1>Hi, I’m Saji. I build software from its smallest parts.</h1>
<p class="soft">I’m a second-year software engineering student at the University of Greenwich in London. I work mostly in Python and C++, and I like algorithms, compilers and maths.</p>
<a class="go" href="#projects">See my projects</a>
</div>
<svg class="desk" viewBox="0 0 600 500" role="group" aria-label="My desk at night. Each object links to a project.">
<defs>
<linearGradient id="sky" x1="0" y1="0" x2="0" y2="1"><stop stop-color="#1f5a6e"/><stop offset="1" stop-color="#f08a6b"/></linearGradient>
<linearGradient id="scr" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#234a4c"/><stop offset="1" stop-color="#17343a"/></linearGradient>
<linearGradient id="pot" x1="0" x2="1"><stop stop-color="#ff9b7d"/><stop offset="1" stop-color="#d95d48"/></linearGradient>
<clipPath id="win"><rect x="36" y="24" width="220" height="228" rx="10"/></clipPath>
</defs>
<rect x="28" y="16" width="236" height="244" rx="16" fill="#0f262c"/>
<g clip-path="url(#win)"><rect x="36" y="24" width="220" height="228" fill="url(#sky)"/><circle cx="196" cy="76" r="24" fill="#ffe3c4"/>
<path d="M36 206h26v-26h22v18h20v-52l10-16 10 16v52h22v-32h30v24h18v-40c0-16 24-16 24 0v40h38v80H36z" fill="#2f6676"/>
<path d="M36 226h34v-16h30v22h36v-26h26v18h34v-22h28v30h32v40H36z" fill="#18414c"/></g>
<path d="M146 24v228M36 138h220" stroke="#0f262c" stroke-width="8"/><rect x="18" y="254" width="256" height="13" rx="5" fill="#8a4a2e"/>
<rect x="-3000" y="380" width="6600" height="700" fill="#8a4a2e"/><rect x="-3000" y="380" width="6600" height="9" fill="#b5673f"/>

<a href="#underground" aria-label="London Underground network project"><g class="lift"><rect x="396" y="24" width="184" height="152" rx="6" fill="#0f262c" opacity=".5" transform="translate(7 8)"/><rect x="396" y="24" width="184" height="152" rx="6" fill="#fff0dc"/>
<g fill="none" stroke-width="8" stroke-linecap="round" stroke-linejoin="round"><path d="M414 62h46l44 44h58" stroke="#d95d48"/><path d="M414 142h50l66-66h32" stroke="#2f7f78"/><path d="M482 42v112" stroke="#6b3d74"/></g>
<g fill="#fff0dc" stroke="#0f262c" stroke-width="4"><circle cx="482" cy="84" r="8"/><circle cx="504" cy="103" r="7"/><circle cx="440" cy="62" r="6"/><circle cx="440" cy="142" r="6"/><circle cx="482" cy="124" r="8"/><circle cx="542" cy="106" r="6"/><circle cx="542" cy="76" r="6"/></g></g>
<text x="496" y="208">Tube network</text></a>

<ellipse cx="312" cy="400" rx="170" ry="12" fill="#5e2f1c"/>
<a href="#outlook" aria-label="OutlookSim email project"><g class="lift"><rect x="194" y="214" width="236" height="164" rx="12" fill="#0a181c"/><rect x="204" y="224" width="216" height="144" rx="5" fill="url(#scr)"/>
<rect x="256" y="252" width="112" height="78" rx="8" fill="#fff0dc"/><path d="M258 324l42-38M366 324l-42-38" stroke="#d9b896" stroke-width="4"/><path d="M258 256l54 42 54-42" fill="none" stroke="#e2603f" stroke-width="7" stroke-linejoin="round"/><circle cx="368" cy="252" r="15" fill="#ff7d5c"/><path d="M364 246l5-3v18" fill="none" stroke="#2b0f0a" stroke-width="4"/>
<path d="M170 378h284l14 18c2 4-1 7-6 7H162c-5 0-8-3-6-7z" fill="#c9d6d6"/><path d="M156 396h312c2 4-1 7-6 7H162c-5 0-8-3-6-7z" fill="#8ba3a5"/></g>
<text x="312" y="440">OutlookSim</text></a>

<ellipse cx="96" cy="402" rx="80" ry="9" fill="#5e2f1c"/>
<a href="#racket" aria-label="Functional email simulator in Racket"><g class="lift"><rect x="30" y="374" width="134" height="26" rx="5" fill="#8fd3e8"/><path d="M42 380v14M150 380v14" stroke="#2b7186" stroke-width="4"/><rect x="42" y="348" width="114" height="26" rx="5" fill="#ffc9a8"/><path d="M54 354v14" stroke="#b5673f" stroke-width="4"/><g transform="rotate(-5 98 270)"><rect x="54" y="206" width="94" height="138" rx="7" fill="#e2603f"/><rect x="54" y="206" width="15" height="138" rx="5" fill="#a83d26"/><path d="M92 242c14-2 16 8 20 20l16 44M112 266l-22 40" fill="none" stroke="#fff0dc" stroke-width="9" stroke-linecap="round"/></g></g>
<text x="96" y="440">Racket</text></a>

<ellipse cx="532" cy="402" rx="58" ry="9" fill="#5e2f1c"/>
<a href="#faces" aria-label="Facial recognition project"><g class="lift"><path d="M556 300l24 98h-14z" fill="#5e2f1c"/><rect x="480" y="272" width="98" height="126" rx="8" fill="#fff0dc"/><rect x="490" y="282" width="78" height="106" rx="3" fill="#2b7186"/><path d="M498 388c0-26 14-34 31-34s31 8 31 34z" fill="#ffc9a8"/><path d="M522 342h14v18c-4 5-10 5-14 0z" fill="#a9653f"/><ellipse cx="529" cy="328" rx="17" ry="21" fill="#c98357"/><path d="M511 328c-3-28 39-30 36 0-4-10-10-13-18-13s-14 3-18 13z" fill="#2a1712"/>
<path d="M500 310v-12h12M546 298h12v12M558 344v12h-12M512 356h-12v-12" fill="none" stroke="#8fd3e8" stroke-width="4" stroke-linecap="round"/></g>
<text x="528" y="440">Face check</text></a>
<g><ellipse cx="206" cy="484" rx="38" ry="7" fill="#5e2f1c"/><path d="M178 452h50v24c0 6-4 10-10 10h-30c-6 0-10-4-10-10z" fill="#8fd3e8"/><path d="M228 458c18-2 18 20 0 18" fill="none" stroke="#8fd3e8" stroke-width="6"/><path class="steam" d="M194 446c-5-6 5-9 0-15M210 446c-5-6 5-9 0-15" fill="none" stroke="#fff0dc" stroke-width="3" stroke-linecap="round"/></g>
</svg>
</div></div></header>

<style>
.lead{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);background:var(--coral);color:#2b0f0a;border-radius:28px;margin-top:36px;overflow:hidden}
.lead>div{padding:clamp(26px,4vw,52px)}
.lead h3{font-size:clamp(28px,3.6vw,40px)}.lead p{margin-top:16px}
.lead ol{list-style:none;margin:0;padding:clamp(26px,4vw,52px);background:#ffc9a8;display:grid;gap:18px;align-content:center}
.lead li b{display:block;font:700 21px Gabarito,sans-serif}
.kind{font-weight:600;font-size:15px}
.set{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0 44px;margin-top:20px}
.set{grid-template-columns:repeat(3,minmax(0,1fr))}.set article{padding-block:34px;border-bottom:1px solid var(--line)}
.set h3{margin:6px 0 12px}.set .kind{color:var(--coral)}
.set .role{margin-top:12px;color:var(--mint)}
@media(max-width:760px){.lead,.set{grid-template-columns:minmax(0,1fr)}}
</style>
<main>
<section class="band" id="projects"><div class="in">
<h2>Projects</h2>
<article class="lead" id="outlook">
<div><span class="kind">Programming Paradigms, pair project in Python</span><h3>OutlookSim, an object-oriented email system</h3>
<p>An email client built around a Mail base class, with Confidential and Personal messages inheriting from it and each behaving in its own way.</p></div>
<ol><li><b>Organise</b>Route mail to folders, and track what’s read or flagged.</li><li><b>Search</b>Find messages by date.</li><li><b>Analyse</b>Get word count, average word length and longest word for personal messages.</li></ol>
</article>
<div class="set">
<article id="racket"><span class="kind">Programming Paradigms</span><h3>Functional email simulator</h3><p class="soft">The same kind of system with no stored state. It finds mail by ID, filters by sender, sorts, soft-deletes to a bin and encrypts confidential messages, using recursion over immutable lists. I tested edge cases such as missing IDs and empty collections.</p><p class="role">Pair project, Racket</p></article>
<article id="underground"><span class="kind">Advanced Algorithms and Data Structures</span><h3>London Underground network model</h3><p class="soft">A team model of the Tube. I designed and built the core network backbone, and made sure it fitted cleanly with everyone else’s modules.</p><p class="role">Group project, I built the backbone component</p></article>
<article id="faces"><span class="kind">Introduction to Artificial Intelligence</span><h3>Facial recognition accuracy</h3><p class="soft">An evaluation of how accurate facial recognition models are, shared as a structured presentation with a recorded demo.</p><p class="role">Team of four, I led the technical evaluation of accuracy metrics</p></article>
</div></div></section>

<style>
#compilers{background:var(--desk)}
#compilers p{margin-top:14px}
.pipe{list-style:none;margin:36px 0 0;padding:0;display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:16px}
.pipe li{background:var(--bg);border-radius:18px;padding:22px;display:grid;grid-template-rows:auto 1fr;gap:18px}
.pipe b{font:700 21px/1.2 Gabarito,sans-serif}
.pipe code{font:500 16px/1.7 ui-monospace,Menlo,Consolas,monospace;color:var(--mint);white-space:pre-wrap;align-self:center}
.pipe svg{width:100%;max-width:170px;align-self:center}
.pipe text{font:600 20px ui-monospace,Menlo,monospace;fill:#2b0f0a;text-anchor:middle}
@media(max-width:860px){.pipe,.set{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:560px){.pipe,.set{grid-template-columns:minmax(0,1fr)}}
</style>
<section class="band" id="compilers"><div class="in">
<h2>How code becomes code</h2>
<p>In my compilers module I use Flex and Bison to work through each stage, from regular expressions and state machines to grammars, semantic analysis and code generation. Here is one line making the trip.</p>
<ol class="pipe"><li><b>Source</b><code>area = w * h</code></li><li><b>Tokens</b><code>ID(area) ASSIGN
ID(w) TIMES ID(h)</code></li><li><b>Syntax tree</b><svg viewBox="0 0 170 130" role="img" aria-label="Assignment node with area on the left and a multiply node of w and h on the right"><path d="M70 22L34 66M70 22l40 44M110 66l-28 44M110 66l28 44" stroke="#fff0dc" stroke-width="3"/><g fill="#8fd3e8"><circle cx="70" cy="22" r="18"/><circle cx="110" cy="66" r="18"/></g><rect x="4" y="52" width="60" height="28" rx="14" fill="#ffc9a8"/><circle cx="82" cy="110" r="17" fill="#ffc9a8"/><circle cx="138" cy="110" r="17" fill="#ffc9a8"/><text x="70" y="28">=</text><text x="110" y="75">*</text><text x="34" y="72">area</text><text x="82" y="116">w</text><text x="138" y="116">h</text></svg></li><li><b>Generated code</b><code>t1 = w * h
area = t1</code></li></ol>
</div></section>

<style>
.uni{display:grid;grid-template-columns:minmax(0,4fr) minmax(0,7fr);gap:36px 56px}
.uni dl{margin:28px 0 0;display:grid;gap:18px}.uni dt{color:var(--soft)}.uni dd{margin:0;font:700 23px/1.25 Gabarito,sans-serif}
.uni ul{list-style:none;margin:0;padding:0}
.uni li{padding:15px 0;border-bottom:1px solid var(--line);font-size:17px}.uni li b{display:block;font:700 22px/1.3 Gabarito,sans-serif;margin-bottom:4px}
.uni li:first-child{padding-top:0}
@media(max-width:760px){.uni{grid-template-columns:minmax(0,1fr)}}
footer{background:var(--coral);color:#2b0f0a;padding:44px max(5vw,18px)}
footer .in{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:12px 32px}
.ways{display:flex;flex-wrap:wrap;gap:0 28px}footer b{font:700 28px/1.15 Gabarito,sans-serif}
footer a{display:inline-flex;align-items:center;min-height:44px;font-weight:600}
</style>
<section class="band" id="studies"><div class="in uni">
<div><h2>Studies and skills</h2>
<dl><div><dt>Degree</dt><dd>BSc (Hons) Software Engineering</dd></div><div><dt>University</dt><dd>University of Greenwich, 2025 to 2028 (expected)</dd></div><div><dt>Before that</dt><dd>Higher secondary education in Computer Science, Kerala, India</dd></div><div><dt>I speak</dt><dd>Malayalam (native) and English</dd></div><div><dt>Also certified in</dt><dd>Barista skills and Level 2 Food Safety</dd></div></dl></div>
<ul aria-label="Skills and modules"><li><b>Languages</b>C++, Python, Racket (Scheme), Prolog</li><li><b>Compiler tools</b>Flex, Bison, lexical analysis, context-free grammars, state machines, parsing</li><li><b>Software engineering</b>Object-oriented and functional programming, data structures and algorithms, software design, unit and edge-case testing, technical documentation</li><li><b>Security and data</b>Cryptography and secure design fundamentals, structured data validation, databases and record systems</li><li><b>Mathematics</b>Linear algebra, calculus, Taylor series, numerical methods</li><li><b>Modules</b>Data Structures and Algorithms, Software Design, Introduction to Compilers, Programming Paradigms, Computer and Communication Systems, Information Security, Introduction to AI, Computational and Numerical Methods</li></ul>
</div></section>
</main>
<footer id="contact"><div class="in"><div><b>Say hello</b><p>I’m looking for a software engineering internship for summer 2027.</p></div><div class="ways"><a href="mailto:sajiaji39@gmail.com">sajiaji39@gmail.com</a><a href="https://linkedin.com/in/saji-johnson">linkedin.com/in/saji-johnson</a></div></div></footer>
</body>
</html>
