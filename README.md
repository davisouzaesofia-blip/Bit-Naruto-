<title>Bit Naruto</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Anton&family=Rubik:wght@400;500;600&display=swap">
<style>
/* Layout: tela única de celular/desktop; cabeçalho fixo, abas, conteúdo rolável e barra inferior com o botão de avançar 1 ano. Visual noturno de vila ninja, azul chakra + laranja de ação. */
:root{
  --bg:#0e1320; --panel:#161d2f; --panel2:#1d2640; --line:#2a3555;
  --fg:#e9ecf5; --muted:#9aa4c0; --chakra:#47c2ff; --fire:#ff7a2f;
  --good:#4ade80; --bad:#ff5468; --gold:#ffc857;
  --display:'Anton',Impact,'Arial Narrow',sans-serif;
  --body:'Rubik',system-ui,-apple-system,'Segoe UI',sans-serif;
  color-scheme:dark;
}
*{box-sizing:border-box}
body{
  background:var(--bg);color:var(--fg);font-family:var(--body);font-size:15px;line-height:1.45;
  padding-left:max(16px,env(safe-area-inset-left,0px));
  padding-right:max(16px,env(safe-area-inset-right,0px));
  padding-block:0;min-height:100vh;
}
button{font:inherit;color:inherit;cursor:pointer}
button:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid var(--chakra);outline-offset:2px}
h1,h2,h3{font-family:var(--display);font-weight:400;letter-spacing:.03em;margin:0;text-wrap:balance}
.wrap{max-width:760px;margin:0 auto;padding-block:16px 120px}
.muted{color:var(--muted)}
.small{font-size:13px}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.grow{flex:1;min-width:0}

/* botões */
.btn{background:var(--panel2);border:1px solid var(--line);border-radius:8px;padding:10px 14px;min-height:44px;transition:transform .08s,border-color .15s}
.btn:hover:not(:disabled){border-color:var(--chakra)}
.btn:active:not(:disabled){transform:scale(.98)}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn.main{background:var(--fire);border-color:var(--fire);color:#1a0e05;font-weight:600}
.btn.main:hover:not(:disabled){border-color:#ffb27d}
.btn.blue{background:var(--chakra);border-color:var(--chakra);color:#06202e;font-weight:600}
.btn.ghost{background:transparent}
.btn.sm{min-height:36px;padding:6px 10px;font-size:13px}

/* início e criação */
.hero{padding-block:36px 8px}
.hero h1{font-size:clamp(44px,12vw,84px);line-height:.95;text-transform:uppercase}
.hero h1 span{color:var(--fire)}
.hero p{max-width:46ch;color:var(--muted);margin:14px 0 0}
.panel{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:14px}
.field{display:flex;flex-direction:column;gap:6px;min-width:0}
.field label{font-size:12px;letter-spacing:.08em;text-transform:uppercase;color:var(--muted)}
.field input,.field select{background:var(--panel2);border:1px solid var(--line);color:var(--fg);border-radius:8px;padding:10px 12px;font:inherit;min-height:44px;width:100%}
.roll{display:grid;gap:12px;margin-top:14px}
.rollhead{display:flex;gap:14px;align-items:center}
.rollhead .clanname{font-family:var(--display);font-size:34px;line-height:1;text-transform:uppercase}
.tag{display:inline-block;border:1px solid var(--line);background:var(--panel2);border-radius:999px;padding:2px 10px;font-size:12px;margin:2px 4px 2px 0}
.tag.rare{border-color:var(--gold);color:var(--gold)}
.tag.dj{border-color:#ff5468;color:#ff8896}
.tag.el{border-color:var(--chakra);color:var(--chakra)}
.kv{display:grid;grid-template-columns:110px 1fr;gap:4px 10px;font-size:14px}
.kv dt{color:var(--muted)}
.kv dd{margin:0;min-width:0}
.pop{animation:pop .35s ease both}
@keyframes pop{from{opacity:.2;transform:translateY(6px)}to{opacity:1;transform:none}}
.shuffle{opacity:.7}

/* barras */
.bars{display:grid;gap:7px}
.bar{display:grid;grid-template-columns:104px 1fr 34px;gap:8px;align-items:center;font-size:13px}
.bar .tr{height:8px;background:#0b1020;border-radius:99px;overflow:hidden;border:1px solid var(--line)}
.bar .fl{height:100%;background:var(--chakra);border-radius:99px;transition:width .4s}
.bar.hp .fl{background:var(--good)}
.bar.bond .fl{background:var(--fire)}
.bar b{font-variant-numeric:tabular-nums;text-align:right;font-weight:500}

/* jogo */
.top{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:var(--bg);padding-block:10px 8px;border-bottom:1px solid var(--line)}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:10;background:var(--bg)}
.who{display:flex;gap:12px;align-items:center}
.who h2{font-size:24px;line-height:1.05}
.pills{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
.pill{background:var(--panel);border:1px solid var(--line);border-radius:999px;padding:3px 12px;font-size:13px;font-variant-numeric:tabular-nums}
.pill b{font-weight:600}
.tabs{display:flex;gap:4px;margin-top:10px;overflow-x:auto}
.tab{flex:1;background:transparent;border:0;border-bottom:3px solid transparent;padding:10px 8px;color:var(--muted);font-weight:500;min-height:44px;white-space:nowrap}
.tab.on{color:var(--fg);border-color:var(--fire)}
.section{margin-top:16px}
.section>h3{font-size:18px;margin-bottom:8px;color:var(--chakra)}
.acts{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:8px}
.act{text-align:left;background:var(--panel);border:1px solid var(--line);border-left:4px solid var(--chakra);border-radius:8px;padding:10px 12px;min-height:60px;display:flex;flex-direction:column;gap:2px}
.act:hover:not(:disabled){border-color:var(--fire);border-left-color:var(--fire)}
.act:disabled{opacity:.4;cursor:not-allowed}
.act b{font-weight:600}
.act span{font-size:12.5px;color:var(--muted)}
.log{display:grid;gap:6px}
.entry{background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:8px 12px;font-size:14px;display:grid;grid-template-columns:44px 1fr;gap:10px}
.entry .ag{font-family:var(--display);color:var(--muted);font-size:18px;line-height:1.2}
.entry.good{border-left:4px solid var(--good)}
.entry.bad{border-left:4px solid var(--bad)}
.entry.big{border-left:4px solid var(--gold);background:var(--panel2)}
.entry.event{border-left:4px solid var(--chakra)}
.entry.info{border-left:4px solid var(--line)}
.yearhead{font-family:var(--display);font-size:20px;margin:10px 0 0;color:var(--fire)}
.bottom{position:fixed;left:0;right:0;bottom:0;z-index:6;background:linear-gradient(180deg,transparent,var(--bg) 35%);padding:18px max(16px,env(safe-area-inset-right,0px)) calc(12px + env(safe-area-inset-bottom,0px)) max(16px,env(safe-area-inset-left,0px))}
.bottom .in{max-width:760px;margin:0 auto;display:flex;gap:10px;align-items:center}
.bottom .btn.main{flex:1;font-size:17px;min-height:52px}
.left{font-size:13px;color:var(--muted);text-align:center;min-width:76px;line-height:1.2}
.left b{display:block;font-family:var(--display);font-size:26px;color:var(--chakra);font-weight:400}

/* laços e listas */
.people{display:grid;gap:10px}
.person{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:12px;display:grid;gap:8px}
.person h4{margin:0;font-size:16px;font-weight:600}
.btns{display:flex;gap:6px;flex-wrap:wrap}
.jut{display:flex;justify-content:space-between;gap:10px;background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:8px 12px;align-items:center}
.rk{font-family:var(--display);width:28px;height:28px;border-radius:6px;display:grid;place-items:center;background:var(--panel2);border:1px solid var(--line);flex:none}
.rk.S{color:var(--gold);border-color:var(--gold)}
.rk.A{color:var(--fire);border-color:var(--fire)}
.rk.B{color:var(--chakra);border-color:var(--chakra)}
.two{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:12px}
.two>*{min-width:0}

/* modal */
.modal{position:fixed;inset:0;z-index:20;background:rgba(5,8,16,.78);display:flex;align-items:flex-end;justify-content:center;padding:0}
.sheet{background:var(--panel);border:1px solid var(--line);border-radius:14px 14px 0 0;width:100%;max-width:640px;max-height:88vh;overflow:auto;padding:16px max(16px,env(safe-area-inset-left,0px)) calc(16px + env(safe-area-inset-bottom,0px))}
.sheet h3{font-size:24px;margin-bottom:10px}
@media(min-width:700px){.modal{align-items:center;padding:16px}.sheet{border-radius:14px}}
.mis{display:grid;grid-template-columns:34px 1fr auto;gap:10px;align-items:center;width:100%;text-align:left;background:var(--panel2);border:1px solid var(--line);border-radius:8px;padding:10px;margin-bottom:8px}
.mis:hover:not(:disabled){border-color:var(--fire)}
.mis:disabled{opacity:.4}
.end{text-align:center;padding-block:30px}
.end h1{font-size:clamp(40px,10vw,70px);text-transform:uppercase;color:var(--bad)}
.crow{display:grid;grid-template-columns:minmax(96px,1.2fr) 1fr 84px;gap:8px;align-items:center;font-size:13px;padding:4px 0;border-bottom:1px solid var(--line)}
.crow.head{font-size:11px;letter-spacing:.06em;text-transform:uppercase}
.crow b{text-align:right;font-weight:500;font-variant-numeric:tabular-nums}
.crow .tr{height:6px;background:#0b1020;border-radius:99px;overflow:hidden;border:1px solid var(--line)}
.crow .fl{height:100%;border-radius:99px}
details>summary{min-height:28px}
.fgrid{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.fgrid>*{min-width:0}
.fighter{padding:10px}
.fighter .bar{grid-template-columns:48px 1fr 30px;font-size:12px}
.blog{background:#0b1020;border:1px solid var(--line);border-radius:8px;padding:8px 10px;max-height:150px;overflow:auto;font-size:13px;margin:10px 0;display:grid;gap:4px}
.blog div{color:var(--muted)}
.blog div:last-child{color:var(--fg)}
.bbtns{display:flex;flex-wrap:wrap;gap:6px;margin-top:6px}
.jl{display:grid;gap:6px;max-height:170px;overflow:auto;margin-top:6px}
.jb{display:flex;justify-content:space-between;align-items:center;gap:8px;text-align:left;width:100%}
.res{font-family:var(--display);font-size:34px;text-transform:uppercase;text-align:center;margin:8px 0}
.sheet:has(.blog){max-height:94vh}
.btn.ok{border-color:var(--good);background:rgba(74,222,128,.14)}
.btn.no{border-color:var(--bad);background:rgba(255,84,104,.14)}
.btn.ok:disabled,.btn.no:disabled{opacity:1}
.vsbox{text-align:center;overflow:hidden}
.vstitle{font-family:var(--display);font-size:42px;text-transform:uppercase;color:var(--fire);animation:vsdrop .5s ease both}
.vsrow{display:grid;grid-template-columns:1fr auto 1fr;gap:6px;align-items:end;margin:14px 0}
.vsside{min-width:0;display:grid;gap:4px;justify-items:center}
.vsside.l{animation:vsl .6s .15s ease both}
.vsside.r{animation:vsr .6s .15s ease both}
.vsart{height:134px;display:flex;align-items:flex-end;justify-content:center;max-width:100%}
.vsart img,.vsart svg{max-width:100%;object-fit:contain}
.vsq{font-family:var(--display);font-size:80px;color:var(--muted)}
.vsname{font-family:var(--display);font-size:20px;line-height:1.1;overflow-wrap:anywhere}
.vsx{font-family:var(--display);font-size:38px;color:var(--gold);align-self:center;animation:vspop .5s .7s ease both}
.vsgo{animation:vsfade .4s 1.2s ease both}
@keyframes vsdrop{from{opacity:0;transform:translateY(-24px)}to{opacity:1;transform:none}}
@keyframes vsl{from{opacity:0;transform:translateX(-60px)}to{opacity:1;transform:none}}
@keyframes vsr{from{opacity:0;transform:translateX(60px)}to{opacity:1;transform:none}}
@keyframes vspop{from{opacity:0;transform:scale(2.2)}to{opacity:1;transform:none}}
@keyframes vsfade{from{opacity:0}to{opacity:1}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}

/* fundo desbloqueável: manto do Hokage (branco com chamas vermelhas) */
body.bg-hokage{
  --bg:#fbf7f0; --panel:#ffffff; --panel2:#f3ece0; --line:#dccfb8;
  --fg:#241719; --muted:#6f5d58; --chakra:#1c78b0; --fire:#d62828;
  --good:#1e8f4e; --bad:#c81e3a; --gold:#a8760a;
  color-scheme:light;
  background:linear-gradient(#fdfbf7,#fbf7f0);
}
body.bg-hokage::before{content:"";position:fixed;left:0;right:0;top:auto;bottom:0;height:min(24vh,170px);z-index:0;pointer-events:none;
  background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 100' preserveAspectRatio='none'%3E%3Cpath fill='%23b91c1c' d='M0 100V66C8 56 14 42 10 24c12 10 18 24 16 40 6-14 10-30 8-50 16 18 20 34 16 54 8-10 12-22 10-34 12 14 16 28 12 42 8-8 12-16 12-26 12 12 16 24 12 34 6-6 8-12 8-18 6 8 8 18 8 30V100z'/%3E%3Cpath fill='%23e63946' d='M0 100V80c6-8 10-18 8-30 8 8 12 18 10 30 6-10 8-22 6-36 10 12 14 24 10 38 6-8 8-16 6-26 10 10 12 20 10 30 6-6 8-12 6-20 8 8 10 18 8 26 6-4 8-10 8-16 6 6 8 12 8 20V100z'/%3E%3C/svg%3E") repeat-x bottom/150px 100%;opacity:.95}
body.bg-hokage .wrap{position:relative;z-index:1}
body.bg-hokage .panel{opacity:1!important}
body.bg-hokage .btn.main{color:#fff}
</style>
<div id="app"></div>
<div id="modal-root"></div>
<script>
/* ===== utilidades ===== */
const rnd=(a,b)=>Math.floor(Math.random()*(b-a+1))+a;
const pick=a=>a[Math.floor(Math.random()*a.length)];
const chance=p=>Math.random()<p;
const clamp=(v,a=0,b=100)=>Math.max(a,Math.min(b,v));
const uid=()=>Math.random().toString(36).slice(2,9);
function wpick(items){let t=items.reduce((s,i)=>s+i.w,0),r=Math.random()*t;for(const i of items){if((r-=i.w)<0)return i}return items[0]}
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));

/* ===== dados ===== */
const ST=['chakra','taijutsu','ninjutsu','genjutsu','inteligencia','velocidade'];
const STL={chakra:'Chakra',taijutsu:'Taijutsu',ninjutsu:'Ninjutsu',genjutsu:'Genjutsu',inteligencia:'Inteligência',velocidade:'Velocidade'};
const VILLAGES=[{n:'Folha',w:50},{n:'Areia',w:12},{n:'Névoa',w:12},{n:'Nuvem',w:13},{n:'Pedra',w:13}];
const ELEMENTS=['Fogo','Vento','Raio','Terra','Água'];
const KGS=['Gelo','Lava','Cristal','Explosão','Tempestade','Vapor','Magnetismo'];

const RAR={comum:{n:'Comum',c:'#9aa4c0'},raro:{n:'Raro',c:'#47c2ff'},lendario:{n:'Lendário',c:'#ffc857'}};
const CLANS=[
 {n:'Fuma',rar:'comum',w:30,d:'Especialistas em shurikens gigantes e armas ninja.',b:{velocidade:6,taijutsu:3}},
 {n:'Onikuma',rar:'comum',w:30,d:'Linhagem de lutadores de força bruta.',b:{taijutsu:6},hp:10},
 {n:'Tenma Izumo',rar:'comum',w:42,d:'Guardiões de selos, portões e barreiras.',b:{inteligencia:5,chakra:3}},
 {n:'Lee',rar:'comum',w:25,d:'Taijutsu puro: pouco talento para ninjutsu, vontade de ferro.',b:{taijutsu:10,velocidade:4,ninjutsu:-4},hp:10},
 {n:'Aburame',rar:'comum',w:25,d:'Hospedam insetos que se alimentam de chakra.',b:{inteligencia:8,chakra:4},hair:['preto','castanho']},
 {n:'Inuzuka',rar:'comum',w:30,d:'Lutam ao lado de companheiros caninos.',b:{velocidade:8,taijutsu:6}},
 {n:'Sem clã',rar:'comum',w:10,d:'Você nasceu longe das grandes linhagens. Tudo que conquistar será seu mérito.',b:{}},
 {n:'Hatake',rar:'raro',w:20,d:'Espadachins prodígios, rápidos e precisos.',b:{velocidade:6,ninjutsu:5,taijutsu:4},hair:['prateado','branco']},
 {n:'Uzumaki',rar:'raro',w:15,d:'Reserva de chakra e vitalidade fora do comum.',b:{chakra:14},hp:15,hair:['ruivo','vermelho-vinho']},
 {n:'Senju',rar:'raro',w:10,d:'Linhagem lendária, com vigor e afinidade com a natureza.',b:{chakra:8,taijutsu:5},hp:10,kgChance:.5,kg:'Madeira'},
 {n:'Nara',rar:'raro',w:30,d:'Estrategistas brilhantes que controlam sombras.',b:{inteligencia:14},hair:['preto','castanho']},
 {n:'Sarutobi',rar:'raro',w:23,d:'Herdeiros da Vontade do Fogo, com domínio de vários elementos.',b:{ninjutsu:6,inteligencia:4},el:['Fogo'],minEl:2},
 {n:'Uchiha',rar:'lendario',w:5,d:'Clã de prodígios do fogo, famoso pelos olhos vermelhos.',b:{ninjutsu:8,genjutsu:6,velocidade:4},el:['Fogo'],doj:'Sharingan',hair:['preto'],eyes:['pretos']},
 {n:'Hyuga',rar:'lendario',w:7,d:'Nobre clã do Punho Gentil, nascido com o Byakugan.',b:{taijutsu:10,chakra:4},doj:'Byakugan',hair:['preto','castanho'],eyes:['perolados']},
 {n:'Kaguya',rar:'lendario',w:0.00015,d:'Clã temido, com ossos usados como arma.',b:{taijutsu:12,chakra:6},hp:10,hair:['branco']},
 {n:'Ōtsutsuki',rar:'lendario',w:0.0067,d:'Linhagem celestial de poder absurdo, quase uma lenda.',b:{chakra:20,ninjutsu:8,genjutsu:8,inteligencia:8,taijutsu:6,velocidade:6},hp:20,doj:'Rinnegan',hair:['branco','prateado']}
];


/* Um clã por personagem. Cada clã é testado com a chance (em %) da tabela, do mais raro ao mais comum.
   Fica o primeiro que acertar. Se ninguém acertar, o sorteio recomeça. */
const TIER_ORDER={lendario:0,raro:1,comum:2};
function clanOrder(){return CLANS.slice().sort((a,b)=>TIER_ORDER[a.rar]-TIER_ORDER[b.rar]||a.w-b.w)}
function pickClan(){
  const o=clanOrder();
  for(let g=0;g<5000;g++){for(const c of o){if(Math.random()*100<c.w)return c}}
  return CLANS.find(c=>c.n==='Sem clã');
}
function myClans(){return (S&&S.clans&&S.clans.length)?S.clans:[S.clan]}

const HAIR={preto:'#16161d',castanho:'#5a3a22','loiro':'#e8c44a',ruivo:'#c2411f','prateado':'#b9c2cf','azul-escuro':'#1f2d5c',branco:'#eef0f5','vermelho-vinho':'#7a1a2e',roxo:'#5b3a8c'};
const EYE={pretos:'#15151a',castanhos:'#6b3f1d',verdes:'#2f9e6b',azuis:'#2f7de1',cinzentos:'#8c95a3',dourados:'#d9a521',violeta:'#8a4fd0',perolados:'#e0defa'};
const FEATS=['Cicatriz no rosto','Marcas de nascença nas bochechas','Sardas','Olheiras profundas','Sorriso largo','Olhar sereno','Franja sobre um dos olhos','Tatuagem no braço','Nenhuma marca especial'];
const BUILDS=['esguio','atlético','robusto','baixinho e ágil','alto e forte'];
const SKINS=['#f6d7bd','#e9bc97','#d09b72','#a8714c','#7b4b30'];

const TALENTS=[
 {n:'Prodígio',d:'Aprende tudo mais rápido (+25% nos treinos).',g:{all:1.25}},
 {n:'Reserva de Chakra Colossal',d:'O chakra cresce muito mais rápido.',g:{chakra:1.6}},
 {n:'Mente Estrategista',d:'A inteligência evolui mais rápido.',g:{inteligencia:1.6}},
 {n:'Corpo de Aço',d:'Taijutsu forte e mais saúde.',g:{taijutsu:1.5},hp:15},
 {n:'Controle Preciso',d:'Ninjutsu e genjutsu evoluem melhor.',g:{ninjutsu:1.4,genjutsu:1.4}},
 {n:'Pés Leves',d:'A velocidade evolui mais rápido.',g:{velocidade:1.6}},
 {n:'Sorte de Principiante',d:'Escapa de situações que deveriam ser fatais.',luck:.1},
 {n:'Carisma Natural',d:'Fazer amizades fica bem mais fácil.',cha:.2},
 {n:'Perseverante',d:'Quase nunca desiste: +10% em todos os treinos.',g:{all:1.1}},
 {n:'Azarado',d:'Coisas ruins acontecem, mas você aprende com elas.',luck:-.05,g:{all:1.15}}
];
const BEAST_T=[{n:'Uma Cauda',b:'Shukaku',w:.6},{n:'Duas Caudas',b:'Matatabi',w:.6},{n:'Três Caudas',b:'Isobu',w:.5},{n:'Quatro Caudas',b:'Son Gokū',w:.45},{n:'Cinco Caudas',b:'Kokuō',w:.45},{n:'Seis Caudas',b:'Saiken',w:.4},{n:'Sete Caudas',b:'Chōmei',w:.35},{n:'Oito Caudas',b:'Gyūki',w:.4},{n:'Nove Caudas',b:'Kurama',w:.25}];
const BEASTS=BEAST_T.map(x=>x.n);
const JIN_P=BEAST_T.reduce((s,x)=>s+x.w,0);
function pickBeast(){let r=Math.random()*100;for(const x of BEAST_T){if(r<x.w)return x.n;r-=x.w}return null}

const MN=['Haruto','Kenji','Sora','Ren','Akira','Daichi','Takeshi','Riku','Yuto','Kaito','Shin','Jiro','Taro','Isamu','Goro','Masaru'];
const FN=['Mei','Aiko','Hana','Yuki','Mio','Emi','Kaede','Saya','Nanami','Rika','Tomoe','Noriko','Ayumi','Chika','Suzu','Fuyu'];
const SN=['Tanaka','Mori','Kuroda','Hayashi','Sato','Ishida','Kimura','Aoki','Mizuno','Takagi','Fujita','Nakano'];
const TRAITS=['Brincalhão','Sério','Competitivo','Tímido','Gentil','Orgulhoso','Preguiçoso','Determinado','Sarcástico','Leal'];

const JUTSUS=[
 {n:'Clone Ilusório',t:'Ninjutsu',r:'E',req:{ninjutsu:5}},
 {n:'Substituição',t:'Ninjutsu',r:'E',req:{velocidade:8}},
 {n:'Transformação',t:'Ninjutsu',r:'E',req:{ninjutsu:6}},
 {n:'Escalada de Chakra',t:'Chakra',r:'D',req:{chakra:15}},
 {n:'Caminhar sobre a Água',t:'Chakra',r:'C',req:{chakra:30}},
 {n:'Clone das Sombras',t:'Ninjutsu',r:'B',req:{chakra:45,ninjutsu:30}},
 {n:'Esfera Giratória',t:'Ninjutsu',r:'A',req:{chakra:50,ninjutsu:50}},
 {n:'Selo de Invocação',t:'Ninjutsu',r:'B',req:{chakra:40,inteligencia:30}},
 {n:'Barreira de Selos',t:'Ninjutsu',r:'A',req:{chakra:60,inteligencia:55}},
 {n:'Bola de Fogo',t:'Fogo',r:'D',el:'Fogo',req:{ninjutsu:15}},
 {n:'Chamas da Fênix',t:'Fogo',r:'C',el:'Fogo',req:{ninjutsu:30}},
 {n:'Dragão de Fogo',t:'Fogo',r:'B',el:'Fogo',req:{ninjutsu:48,chakra:40}},
 {n:'Grande Aniquilação de Fogo',t:'Fogo',r:'A',el:'Fogo'
