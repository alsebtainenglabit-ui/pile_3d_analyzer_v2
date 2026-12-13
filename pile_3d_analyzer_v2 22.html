<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Pile 3D Analyzer</title>
<script type="importmap">{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"}}</script>
<style>
:root{--ink:#14262e;--mut:#667982;--line:#d5dfe3;--bg:#eef2f3;--card:#fff;--pri:#0d6b5f;--pri2:#e6f3f0;--warn:#a5651a;--bad:#b3303a}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:"Segoe UI",Tahoma,Arial,sans-serif;font-size:14px}
button,input,select{font:inherit}button{cursor:pointer}:focus-visible{outline:3px solid #2a9d8f;outline-offset:2px}
.app{max-width:1200px;margin:auto;padding:16px;display:flex;flex-direction:column;gap:14px}
.top{background:#12303a;color:#fff;border-radius:10px;padding:14px 18px;display:flex;flex-wrap:wrap;gap:14px;align-items:center;justify-content:space-between}
.co{display:flex;gap:12px;align-items:center;min-width:0}.logo{width:54px;height:54px;border-radius:8px;background:#ffffff1a;border:1px solid #ffffff44;display:grid;place-items:center;overflow:hidden;font-size:22px}
.logo img{width:100%;height:100%;object-fit:contain;background:#fff}#coPhoto{height:54px;border-radius:8px;max-width:140px;object-fit:cover}
#coName{background:transparent;border:0;border-bottom:1px dashed #ffffff66;color:#fff;font-size:18px;font-weight:700;width:min(320px,70vw);padding:2px 0}
#coName::placeholder{color:#ffffffaa}.top small{display:block;color:#bcd2d8;margin-top:3px}
.ctl{display:flex;flex-wrap:wrap;gap:10px;align-items:end}.ctl label{font-size:11px;color:#bcd2d8;display:flex;flex-direction:column;gap:3px}
.ctl select,.ctl input[type=file]{background:#ffffff14;border:1px solid #ffffff44;color:#fff;border-radius:6px;padding:6px;max-width:170px}.ctl option{color:#000}
.sec{background:var(--card);border:1px solid var(--line);border-radius:10px}.sh{padding:12px 16px;border-bottom:1px solid var(--line)}
.sh h2{margin:0;font-size:16px}.sh p{margin:3px 0 0;color:var(--mut);font-size:12px}.sb{padding:14px 16px}
.drop{border:2px dashed #9db3bb;border-radius:8px;padding:18px;text-align:center;background:#f8fbfb}
.banner{margin-top:10px;padding:10px 12px;border-radius:8px;font-size:13px;line-height:1.7}.banner.ok{background:var(--pri2);color:#0b5a4f;border:1px solid #a9d6cd}
.banner.wr{background:#fff4de;color:#7a4e10;border:1px solid #efd7a4}.banner.er{background:#fdebed;color:var(--bad);border:1px solid #f0b9bf}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.f label{display:block;font-size:11px;color:var(--mut);margin-bottom:4px}
.f input,.f select{width:100%;padding:8px;border:1px solid #c6d3d8;border-radius:6px;background:#fff;color:var(--ink)}
.row{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.btn{border:0;border-radius:6px;padding:9px 14px;background:#e4ecee;color:#233a42}.btn.p{background:var(--pri);color:#fff}
.chips{display:flex;gap:6px;flex-wrap:wrap;margin:12px 0}.chip{border:1px solid var(--line);background:#fff;border-radius:6px;padding:6px 12px}.chip.on{background:var(--pri);border-color:var(--pri);color:#fff}
h3{font-size:13px;margin:14px 0 8px}.tw{overflow-x:auto}table{border-collapse:collapse;width:100%;font-size:12px}th,td{padding:7px 8px;border-bottom:1px solid #e3eaec;text-align:start;white-space:nowrap}
th{background:#f3f7f8;font-weight:600}tr.on td{background:var(--pri2)}.w{color:var(--warn)}.b{color:var(--bad)}.g{color:var(--pri)}
#log{font-size:12px;line-height:1.8;max-height:200px;overflow:auto;background:#f6f9fa;border:1px solid var(--line);border-radius:6px;padding:8px 10px}
.viewer{height:540px;position:relative;background:radial-gradient(ellipse at 50% 40%,#fbfdfd,#e3ebee);border-radius:0 0 10px 10px;overflow:hidden}
.viewer canvas{width:100%;height:100%;display:block}.vl{position:absolute;top:10px;inset-inline-end:12px;background:#fffd;border:1px solid var(--line);border-radius:6px;padding:7px 10px;font-size:12px}
.vm{position:absolute;inset:0;display:grid;place-items:center;color:var(--bad);padding:20px;text-align:center;pointer-events:none}.vm[hidden]{display:none}.vc{display:flex;flex-wrap:wrap;gap:14px;align-items:center;padding:10px 16px;border-top:1px solid var(--line);font-size:12px}.vc label{display:flex;gap:6px;align-items:center}.vc select{padding:6px;border-radius:6px;border:1px solid #c6d3d8}
.lg{display:flex;gap:14px;flex-wrap:wrap;padding:10px 16px;font-size:12px;color:var(--mut)}.dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-inline-end:5px}
.note{font-size:11px;color:var(--mut);line-height:1.7;margin-top:8px}.toast{position:fixed;bottom:18px;inset-inline-start:18px;background:#12303a;color:#fff;padding:11px 15px;border-radius:8px;opacity:0;transition:.2s;pointer-events:none;z-index:9;max-width:80vw}.toast.show{opacity:1}
#pa{display:none}
@media(max-width:800px){.grid{grid-template-columns:1fr 1fr}.viewer{height:400px}}
@media print{@page{size:A4;margin:12mm}body{background:#fff}.app>*:not(#pa){display:none!important}#pa{display:block!important;font-size:11px}#pa .ph{display:flex;gap:12px;align-items:center;border-bottom:2px solid #12303a;padding-bottom:8px;margin-bottom:10px}#pa img.lo{height:48px}#pa img.sn{width:100%;max-height:420px;object-fit:contain;border:1px solid #ccc;margin-top:8px}#pa td,#pa th{white-space:normal}}
</style>
</head>
<body>
<div class="app">
<header class="top">
 <div class="co"><div class="logo" id="logoBox">⌁</div><div><input id="coName" data-p="co" autocomplete="organization"><small data-i="sub"></small></div><img id="coPhoto" alt="" hidden></div>
 <div class="ctl">
  <label><span data-i="lang"></span><select id="selLang"><option value="ar">العربية</option><option value="en">English</option></select></label>
  <label><span data-i="unit"></span><select id="selUnit"><option value="cm">cm</option><option value="m">m</option></select></label>
  <label><span data-i="logo"></span><input type="file" id="fLogo" accept="image/*"></label>
  <label><span data-i="photo"></span><input type="file" id="fPhoto" accept="image/*"></label>
 </div>
</header>

<section class="sec" id="s1"><div class="sh"><h2 data-i="s1"></h2><p data-i="s1d"></p></div><div class="sb">
 <div class="drop"><input type="file" id="pdfFile" accept="application/pdf,.pdf"></div><div id="banner"></div></div></section>

<section class="sec" id="s2"><div class="sh"><h2 data-i="s2"></h2><p data-i="s2d"></p></div><div class="sb"><div id="log"></div></div></section>

<section class="sec" id="s3"><div class="sh"><h2 data-i="s3"></h2><p data-i="s3d"></p></div><div class="sb">
 <h3 data-i="hRep" style="margin-top:0"></h3>
 <div class="grid">
  <div class="f"><label data-i="rNo"></label><input id="rNo"></div><div class="f"><label data-i="rDate"></label><input id="rDate" type="date"></div>
  <div class="f"><label data-i="rProj"></label><input id="rProj"></div><div class="f"><label data-i="rStd"></label><input id="rStd"></div><div class="f"><label data-i="rEq"></label><input id="rEq"></div><div class="f"><label data-i="rConc"></label><input id="rConc"></div>
 </div>
 <div class="chips" id="chips"></div>
 <div class="grid">
  <div class="f"><label data-i="fId"></label><input id="fId"></div>
  <div class="f"><label><span data-i="fL"></span> (<span class="u"></span>)</label><input id="fL" type="number" step="any"></div>
  <div class="f"><label><span data-i="fD"></span> (<span class="u"></span>)</label><input id="fD" type="number" step="any"></div>
  <div class="f"><label><span data-i="fC"></span> (m/s)</label><input id="fC" type="number" step="any"></div>
  <div class="f"><label><span data-i="fTb"></span> (ms)</label><input id="fTb" type="number" step="any"></div>
  <div class="f"><label data-i="fDef"></label><select id="fDef"></select></div>
  <div class="f"><label><span data-i="fDepth"></span> (<span class="u"></span>)</label><input id="fDepth" type="number" step="any"></div>
  <div class="f"><label><span data-i="fExt"></span> (<span class="u"></span>)</label><input id="fExt" type="number" step="any"></div>
  <div class="f"><label data-i="fAz"></label><input id="fAz" type="number" step="any"></div><div class="f"><label data-i="fNk"></label><select id="fNk"></select></div>
  <div class="f"><label data-i="fCw"></label><input id="fCw" type="number" step="any"></div><div class="f"><label><span data-i="fCd"></span> (<span class="u"></span>)</label><input id="fCd" type="number" step="any"></div>
  <div class="f"><label><span data-i="fCl"></span> (<span class="u"></span>)</label><input id="fCl" type="number" step="any"></div><div class="f"><label><span data-i="fVd"></span> (<span class="u"></span>)</label><input id="fVd" type="number" step="any"></div>
  <div class="f"><label><span data-i="fVo"></span> (<span class="u"></span>)</label><input id="fVo" type="number" step="any"></div>
  <div class="f"><label data-i="fR"></label><input id="fR" type="number" step="any" min="-1" max="1"></div>
  <div class="f"><label data-i="fdA"></label><input id="fdA" type="number" step="any"></div>
  <div class="f"><label data-i="fCls"></label><input id="fCls"></div>
 </div>
 <div class="row"><button class="btn p" id="bSave" data-i="save"></button><button class="btn" id="bAdd" data-i="add"></button><button class="btn" id="bDel" data-i="del"></button></div>
 <p class="note" data-i="noteIn"></p></div></section>

<section class="sec" id="s4"><div class="sh"><h2 data-i="s4"></h2><p data-i="s4d"></p></div><div class="sb"><div class="tw" id="res"></div><p class="note" data-i="noteRes"></p></div></section>

<section class="sec" id="s5"><div class="sh"><h2 data-i="s5"></h2><p data-i="s5d"></p></div>
 <div class="viewer" id="viewer"><canvas id="cv"></canvas><div class="vl" id="vl"></div><div class="vm" id="vm" hidden></div></div>
 <div class="lg" id="lg"></div>
 <div class="vc"><label><span data-i="vLevel"></span><input type="range" id="lvl" min="0" max="1000" value="500"><b id="lvlv"></b></label><label><span data-i="vOp"></span><select id="vOp"><option value="0" data-i="vSem"></option><option value="1" data-i="vOpq"></option></select></label><label><span data-i="vEx"></span><input type="range" id="exg" min="1" max="4" step=".5" value="1"><b id="exv">×1</b></label><button class="btn" id="bClose" data-i="vClose"></button><button class="btn" id="bReset" data-i="vReset"></button></div>
 <p class="note" style="padding:0 16px 12px" data-i="vNote"></p>
 <div class="sb" style="border-top:1px solid var(--line)"><div class="row" style="margin-top:0;align-items:center">
  <label for="selExp" data-i="exp"></label><select id="selExp" style="padding:8px;border-radius:6px;border:1px solid #c6d3d8"></select><button class="btn p" id="bExp" data-i="expGo"></button></div></div></section>
<div id="pa"></div>
</div>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
'use strict';
const $=id=>document.getElementById(id),esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
/* ---------- i18n: [ar, en] ---------- */
const D={
sub:['تصوير وتحليل سلامة الركائز بطريقة PIT','Pile integrity (PIT) analysis & 3D imaging'],co:['اسم الشركة','Company name'],lang:['اللغة','Language'],unit:['وحدة الطول','Length unit'],logo:['شعار الشركة','Company logo'],photo:['صورة الشركة','Company photo'],
s1:['1 · استيراد التقرير','1 · Import report'],s1d:['اختر ملف PDF نصياً؛ تُقرأ كل صفحاته وتُملأ الحقول تلقائياً','Choose a text-based PDF; all pages are read and fields are filled automatically'],
s2:['2 · المعالجة والتحليل','2 · Processing & analysis'],s2d:['سجل الاستخراج مع التحقق الحسابي','Extraction log with computational checks'],
s3:['3 · البيانات','3 · Data'],s3d:['راجع القيم المستخرجة أو عدّلها ثم احفظ','Review or edit extracted values, then save'],hRep:['بيانات التقرير','Report data'],
rNo:['رقم التقرير','Report No.'],rDate:['تاريخ الفحص','Test date'],rProj:['المشروع','Project'],rStd:['المواصفة','Standard'],rEq:['جهاز الفحص','Test instrument'],rConc:['رتبة الخرسانة','Concrete grade'],
fId:['رقم الركيزة','Pile ID'],fL:['طول الركيزة L','Pile length L'],fD:['القطر D','Diameter D'],fC:['سرعة الموجة c','Wave speed c'],fTb:['زمن انعكاس القاعدة المقاس t_b,m','Measured toe time t_b,m'],
fDef:['نوع الحالة','Condition'],fDepth:['عمق العيب x_d','Defect depth x_d'],fExt:['امتداد العيب ℓ / عرض الشق','Defect extent ℓ / crack width'],fR:['معامل الانعكاس R','Reflection coeff. R'],fdA:['تغير المقطع ΔA (%)','Section change ΔA (%)'],fCls:['التصنيف','Class'],
save:['حفظ التعديلات','Save changes'],add:['إضافة ركيزة','Add pile'],del:['حذف الركيزة','Delete pile'],
noteIn:['إن لم يرد R أو ΔA في التقرير تُستخدم قيم افتراضية موسومة بـ † للعرض فقط.','If R or ΔA is absent from the report, default values flagged † are used for display only.'],
s4:['4 · النتائج المحسوبة','4 · Computed results'],s4d:['t = 2x/c · β = Z₂/Z₁ = (1+R)/(1−R) · D_def = D·√β','t = 2x/c · β = Z₂/Z₁ = (1+R)/(1−R) · D_def = D·√β'],
noteRes:['† قيمة افتراضية غير مستخرجة من التقرير. β تفترض ثبات الكثافة وسرعة الموجة (Z=ρcA)، فيكون β=A₂/A₁. PIT لا يحدد شكل العيب ثلاثياً بشكل مؤكد، والمجسم تمثيل مبني على هذه القيم.','† Default, not taken from the report. β assumes constant density and wave speed (Z=ρcA), so β=A₂/A₁. PIT cannot confirm the 3D shape of a defect; the model visualises these values.'],
s5:['5 · المجسم ثلاثي الأبعاد','5 · 3D model'],s5d:['اسحب للتدوير · عجلة الفأرة للتقريب','Drag to rotate · wheel to zoom'],
exp:['صيغة التصدير','Export format'],expGo:['تصدير / طباعة','Export / Print'],
e1:['تقرير كامل - كل الركائز (طباعة / PDF)','Full report - all piles (Print / PDF)'],e2:['الركيزة المختارة (طباعة / PDF)','Selected pile (Print / PDF)'],e3:['صورة المجسم PNG','3D image PNG'],e4:['جدول CSV','CSV table'],e5:['بيانات JSON','JSON data'],
intact:['سليمة','Intact'],necking:['تخصر','Necking'],expansion:['انتفاخ','Bulge / expansion'],crack:['شق / تشقق','Crack'],void:['فجوة / تكهف','Void'],broken:['كسر / انفصال','Break'],
cTb:['t_b=2L/c (ms)','t_b=2L/c (ms)'],cTd:['t_d=2x_d/c (ms)','t_d=2x_d/c (ms)'],cCe:['c_eff=2L/t_b,m (m/s)','c_eff=2L/t_b,m (m/s)'],cB:['β=Z₂/Z₁','β=Z₂/Z₁'],cDA:['ΔA (%)','ΔA (%)'],cDd:['D_def','D_def'],cEx:['ℓ','ℓ'],cChk:['التحقق','Check'],
ok:['سليم حسابياً','Consistent'],wInv:['قيم L أو D أو c غير صالحة','Invalid L, D or c'],wC:['سرعة الموجة خارج 2500–5500 m/s','Wave speed outside 2500–5500 m/s'],wDepth:['عمق العيب مفقود أو خارج [0,L]','Defect depth missing or outside [0,L]'],
wSign:['إشارة R/ΔA لا تناسب نوع الحالة','Sign of R/ΔA does not match condition'],wR:['|R| يجب أن يكون أقل من 1','|R| must be below 1'],wCe:['انحراف c_eff عن c أكبر من 5%','c_eff deviates from c by more than 5%'],
mLoad:['جارٍ قراءة الملف...','Reading file...'],mNoText:['لا يوجد نص قابل للاستخراج (ملف ممسوح؟ يلزم OCR). أدخل البيانات يدوياً.','No extractable text (scanned file? OCR needed). Enter data manually.'],
mNoP:['لم تُعرف ركائز في النص؛ أدخل البيانات يدوياً.','No piles recognised in the text; enter data manually.'],mSave:['تم الحفظ وتحديث التحليل والمجسم','Saved; analysis and model updated'],
mFail:['فشل قراءة الملف: ','Could not read file: '],mNo3d:['تعذر تحميل مكتبة الرسم ثلاثي الأبعاد (تحقق من الإنترنت أو WebGL). بقية الصفحة تعمل.','Could not load the 3D library (check internet/WebGL). The rest of the page works.'],
vAss:['(قيمة افتراضية)','(default value)'],none:['لا يوجد','none'],fAz:['اتجاه العيب (زاوية °)','Defect azimuth (°)'],fNk:['اتجاه التخصر','Necking direction'],nkAll:['من كل الاتجاهات','All around'],nkOne:['من جهة واحدة','One side only'],fCw:['عرض الشق w (mm)','Crack width w (mm)'],fCd:['عمق الشق d (نحو المحور)','Crack depth d (radial)'],fCl:['طول الشق ℓ (قوس محيطي)','Crack length ℓ (arc)'],fVd:['قطر الفجوة Ø','Void diameter Ø'],fVo:['إزاحة مركز الفجوة e','Void centre offset e'],
vLevel:['المستوى','Level'],vOp:['الشفافية','Opacity'],vSem:['شبه شفاف (يُظهر الداخل)','Semi-transparent (shows inside)'],vOpq:['معتم','Opaque'],vEx:['تكبير نصف القطر','Radial scale'],vClose:['تقريب على العيب','Zoom to defect'],vReset:['إعادة العرض','Reset view'],
vNote:['اسحب للتدوير، زر الفأرة الأيمن للتحريك، العجلة للتقريب، والمنزلق للانتقال إلى أي مستوى. الزوايا 0° و90° و180° و270° مرسومة على رأس الركيزة. أبعاد الشق وقطر الفجوة واتجاه التخصر لا يحددها فحص PIT ولا يذكرها هذا التقرير؛ تُدخل من فحص تكميلي، وما لم يُدخل يظهر بقيم افتراضية †. تُرسم الأبعاد الدقيقة بحد أدنى بصري للرؤية.','Drag to rotate, right-drag to pan, wheel to zoom, slider to move to any level. Angles 0°/90°/180°/270° are drawn on the pile top. Crack size, void diameter and necking direction are not determined by PIT nor stated in this report; enter them from a supplementary test, otherwise defaults flagged † are drawn. Very fine features are drawn at a minimum visible size.'],
sG:['هندسة العيب (الموقع والأبعاد)','Defect geometry (location & size)'],gLv:['المستوى x_d','Level x_d'],gAz:['الاتجاه °','Azimuth °'],gSz:['الأبعاد','Dimensions'],wVoid:['الفجوة تتجاوز مقطع الركيزة','Void exceeds the pile section'],wCrack:['عمق/طول الشق يتجاوز المقطع','Crack depth/length exceeds the section'],mm:['مكتوب','']
};
let lang='ar',unit='cm',piles=[],sel=0,rep={no:'',date:'',proj:'',std:''},logs=[],three=null;
const t=k=>D[k]?D[k][lang==='ar'?0:1]:k,U=()=>unit==='m'?.01:1,fmt=(v,d=2)=>v==null||!isFinite(v)?'—':(+v).toFixed(d);
const DEFS=['intact','necking','expansion','crack','void','broken'],COL={intact:'#9aaab4',necking:'#d49a3a',expansion:'#3c9cbd',crack:'#7b4fb0',void:'#2f3e4e',broken:'#c83d46'};
const K0={necking:.64,expansion:1.44,void:.36,crack:.7,broken:0};
const SAMPLE=[['P-01','intact',null,null],['P-02','necking',1150,'الفئة الثانية'],['P-03','expansion',1600,'الفئة الثانية'],['P-04','broken',1420,'الفئة الرابعة']].map((a,i)=>({id:a[0],L:2500,D:100,c:[4000,3960,4020,3850][i],tbm:null,defect:a[1],depth:a[2],ext:null,R:null,dA:null,cls:a[3]||''}));
/* ---------- engineering calculations (lengths in cm internally) ---------- */
function calc(p){const o={w:[],def:p.defect!=='intact'};
 if(!(p.L>0&&p.D>0&&p.c>0)){o.w.push('wInv');return o}
 const Lm=p.L/100;o.tb=2*Lm/p.c*1000;
 if(p.tbm>0){o.ce=2*Lm/(p.tbm/1000);o.dc=(o.ce-p.c)/p.c*100;if(Math.abs(o.dc)>5)o.w.push('wCe')}
 if(p.c<2500||p.c>5500)o.w.push('wC');
 if(!o.def){o.k=1;return o}
 const d=p.defect,ge=o.geo={az:p.az??0,aaz:p.az==null};
 if(p.depth==null||p.depth<0||p.depth>p.L)o.w.push('wDepth');else o.td=2*p.depth/100/p.c*1000;
 let k;
 if(p.R!=null){if(Math.abs(p.R)>1||p.R===1){o.w.push('wR')}else{k=p.R<=-1?0:(1+p.R)/(1-p.R)}}
 else if(p.dA!=null&&p.dA>=-100)k=1+p.dA/100;
 if(d==='void'){ge.vd=p.vd??.4*p.D;ge.avd=p.vd==null;ge.vo=p.vo??0;if(k==null){k=Math.max(0,1-(ge.vd/p.D)**2);o.ak=p.vd==null}if(ge.vd/2+Math.abs(ge.vo)>p.D/2+1e-9)o.w.push('wVoid')}
 if(k==null){k=K0[d];o.ak=true}
 o.k=k;o.R=p.R!=null&&Math.abs(p.R)<1?p.R:(k-1)/(k+1);o.dA=(k-1)*100;o.Dd=p.D*Math.sqrt(k);
 if(p.ext!=null&&p.ext>=0)o.ext=p.ext;else{o.ext=d==='crack'?1:p.D;o.ae=true}
 if(d==='crack'){ge.cw=p.cw??.5;ge.cd=p.cd??.2*p.D;ge.cl=p.cl??.25*Math.PI*p.D;ge.ac=p.cw==null||p.cd==null||p.cl==null;if(ge.cd>p.D/2||ge.cl>Math.PI*p.D+1e-9)o.w.push('wCrack')}
 if(d==='necking'){ge.nk=p.nk||'all';ge.ank=!p.nk;if(ge.nk==='one'&&k<1){const f=1-k;let lo=0,hi=2*Math.PI;for(let i=0;i<50;i++){const m=(lo+hi)/2;if((m-Math.sin(m))/(2*Math.PI)<f)lo=m;else hi=m}ge.h=p.D/2*(1-Math.cos(lo/2))}}
 if(!o.ak&&((d==='expansion')!==(k>1)&&k!==1))o.w.push('wSign');
 return o}
/* ---------- PDF extraction ---------- */
const NORM=s=>String(s||'').replace(/[\u0660-\u0669]/g,c=>c.charCodeAt(0)-1632).replace(/[\u06f0-\u06f9]/g,c=>c.charCodeAt(0)-1776).replace(/\u066b/g,'.').replace(/[\u2013\u2014\u2212]/g,'-').replace(/\s+/g,' ').trim();
const toCm=(v,u)=>{v=+v;return u==='mm'?v/10:u==='m'?v*100:v};
async function readPdf(file){const pdfjs=await import('https://cdn.jsdelivr.net/npm/pdfjs-dist@4.10.38/build/pdf.min.mjs');
 pdfjs.GlobalWorkerOptions.workerSrc='https://cdn.jsdelivr.net/npm/pdfjs-dist@4.10.38/build/pdf.worker.min.mjs';
 const pdf=await pdfjs.getDocument({data:await file.arrayBuffer()}).promise,pg=[];
 for(let n=1;n<=pdf.numPages;n++){const c=await(await pdf.getPage(n)).getTextContent();pg.push(c.items.map(i=>i.str||'').join(' '))}
 return{pages:pdf.numPages,text:NORM(pg.join(' ')),raw:pg.join(' ')}}
const FIXL=w=>w.normalize('NFKC');
function rtlFix(x){return x.split(/\s{3,}/).map(w=>w.trim().split(/\s+/).map(FIXL).reverse().join('')).reverse().join(' ').trim()}
const ENDEF=[['broken',/\bbroken\b|\bseparat/i],['crack',/\bcrack/i],['void',/\bvoid\b|\bcavit/i],['necking',/\bneck/i],['expansion',/\bexpansion\b|\bbulge/i],['intact',/\bintact\b/i]];
const ARDEF=[['broken',/\u0643\u0633\u0631|\u0627\u0646\u0641\u0635\u0627\u0644/],['crack',/\u062a\u0634\u0642\u0642|\u0634\u0642\u0648\u0642/],['void',/\u0641\u062c\u0648\u0629/],['necking',/\u062a\u062e\u0635\u0631/],['expansion',/\u0627\u0646\u062a\u0641\u0627\u062e/]];
function parseReport(tx,raw){const lg=[],g=(re,i=1)=>{const m=tx.match(re);return m?m[i]:null},r={};
 r.no=g(/\b([A-Z]{2,6}-\d{4}-\d{2,6})\b/)||g(/(?:report\s*(?:no\.?|number))\s*[:#]?\s*([A-Za-z0-9\-\/]+)/i);
 let d=g(/\bdate\b[^\d]{0,15}(\d{4}[-\/.]\d{1,2}[-\/.]\d{1,2}|\d{1,2}[-\/.]\d{1,2}[-\/.]\d{4})/i)||g(/\b(\d{4}-\d{2}-\d{2})\b/);
 if(d){const a=d.split(/[-\/.]/);if(a[0].length<4)a.reverse();d=a[0]+'-'+a[1].padStart(2,'0')+'-'+a[2].padStart(2,'0')}r.date=d;
 const pb=(raw||'').match(/\[([^\[\]]*[\u0600-\u06FF\uFB50-\uFEFF][^\[\]]*)\]/);
 r.proj=pb?(/[\uFB50-\uFEFF]/.test(pb[1])?rtlFix(pb[1]):pb[1].trim()):g(/project\s*[:\-]\s*(.{3,70}?)(?=\s(?:report|date|location|client)|$)/i);
 r.std=[...new Set((tx.match(/ASTM\s*D\s*\d+|JGJ\s*\d+(?:-\d{4})?/gi)||[]).map(s=>s.replace(/\s+/g,' ').toUpperCase()))].join(' / ');
 r.eq=g(/(TBT-P\d+\s+Pile\s+Integrity\s+Tester)/i)||g(/\b(TBT-P\d+)\b/);r.conc=g(/\b(C\d{2}\s*\(f'c\s*=\s*\d+\s*MPa\))/i)||g(/\b(C\d{2})\b/);
 [['no','rNo'],['date','rDate'],['proj','rProj'],['std','rStd'],['eq','rEq'],['conc','rConc']].forEach(([k,l])=>lg.push((r[k]?'✔ ':'✘ ')+t(l)+': '+(r[k]||t('none'))));
 const nm=(re,lo,hi)=>{const m=tx.match(re);return m&&+m[1]>=lo&&+m[1]<=hi?+m[1]:null};
 const gL=(nm(/([\d.]+)\s*m\b(?!\s*\/)/,3,100)??null),gDm=nm(/([\d.]+)\s*mm\b/,200,3000),gC=nm(/([\d.]+)\s*m\s*\/\s*s/,2000,6500);
 const ids=[],re=/\bP\s?-\s?(\d{2})\b/g;let m;while((m=re.exec(tx)))ids.push({id:'P-'+m[1],pos:m.index});
 const occ={};ids.forEach((x,i)=>{const e=Math.min(i+1<ids.length?ids[i+1].pos:tx.length,x.pos+700);(occ[x.id]=occ[x.id]||[]).push(tx.slice(x.pos,e))});
 const ps=Object.keys(occ).sort().map(id=>{const row=occ[id][0],all=occ[id].join(' '),gn=re=>{const q=all.match(re);return q?+q[1]:null};
  const nums=[...row.replace(/^P\s?-\s?\d{2}/,'').matchAll(/\b\d+(?:\.\d+)?\b/g)].map(q=>+q[0]),vi=nums.findIndex(v=>v>=2000&&v<=6500),rowC=vi>=0?nums[vi]:null,rowD=vi>=0?(nums.slice(vi+1).find(v=>v>0&&v<=200)??null):null;
  let df=null;for(const[k,rx]of ENDEF)if(rx.test(all)){df=k;break}
  if(!df){const ar=all.replace(/\u06cc/g,'\u064a').replace(/\u06a9/g,'\u0643');for(const[k,rx]of ARDEF)if(rx.test(ar)){df=k;break}}df=df||'intact';
  const dm=df==='intact'?null:(gn(/(?:@|\bat)\s*([\d.]+)\s*m\b/i)??rowD),L=gn(/\bL\s*=\s*([\d.]+)\s*m\b/i)??gL,cl=row.match(/\(\s*(IV|III|II|I)\s*\)/);
  const p={id,L:L==null?0:L*100,D:gDm==null?0:gDm/10,c:gn(/\bC\s*=\s*([\d.]+)\s*m\s*\/\s*s/i)??rowC??gC??0,tbm:gn(/t_bottom\s*=\s*([\d.]+)\s*ms/i),defect:df,depth:dm==null?null:dm*100,ext:null,R:null,dA:null,cls:cl?'Class '+cl[1]:''};
  const miss=[];if(!p.L)miss.push('L');if(!p.D)miss.push('D');if(!p.c)miss.push('c');if(df!=='intact'&&p.depth==null)miss.push('x_d');if(!p.cls)miss.push(t('fCls'));
  lg.push((miss.length?'⚠ ':'✔ ')+id+' · '+t(df)+' · L='+fmt(p.L,1)+' D='+fmt(p.D,1)+' c='+fmt(p.c,0)+(p.depth!=null?' x_d='+fmt(p.depth,1):'')+(p.tbm?' t_b='+p.tbm:'')+(p.cls?' · '+p.cls:'')+' (cm, m/s, ms)'+(miss.length?' — '+(lang==='ar'?'غير مستخرج: ':'missing: ')+miss.join(', '):''));return p});
 return{rep:r,piles:ps,log:lg}}
/* ---------- UI ---------- */
function toast(s){const e=$('toast');e.textContent=s;e.classList.add('show');clearTimeout(toast.t);toast.t=setTimeout(()=>e.classList.remove('show'),3200)}
function banner(cls,txt){$('banner').innerHTML='<div class="banner '+cls+'" role="alert">'+txt+'</div>'}
function i18n(){document.documentElement.lang=lang;document.documentElement.dir=lang==='ar'?'rtl':'ltr';
 document.querySelectorAll('[data-i]').forEach(e=>e.textContent=t(e.dataset.i));document.querySelectorAll('[data-p]').forEach(e=>e.placeholder=t(e.dataset.p));
 document.querySelectorAll('.u').forEach(e=>e.textContent=unit);
 $('fDef').innerHTML=DEFS.map(k=>`<option value="${k}">${esc(t(k))}</option>`).join('');
 {const v=$('fNk').value;$('fNk').innerHTML='<option value="">—</option><option value="all">'+esc(t('nkAll'))+'</option><option value="one">'+esc(t('nkOne'))+'</option>';$('fNk').value=v}
 const ev=$('selExp').value||'0';$('selExp').innerHTML=['e1','e2','e3','e4','e5'].map((k,i)=>`<option value="${i}">${esc(t(k))}</option>`).join('');$('selExp').value=ev;
 $('lg').innerHTML=DEFS.map(k=>`<span><i class="dot" style="background:${COL[k]}"></i>${esc(t(k))}</span>`).join('')}
const dv=v=>v==null?'':+(v*U()).toFixed(4),sv=id=>{const v=$(id).value;return v===''?null:+v},lv=id=>{const v=sv(id);return v==null?null:v/U()};
function fillForm(){const p=piles[sel];['rNo:no','rDate:date','rProj:proj','rStd:std','rEq:eq','rConc:conc'].forEach(s=>{const[a,b]=s.split(':');$(a).value=rep[b]||''});
 if(!p)return;$('fId').value=p.id;$('fL').value=dv(p.L);$('fD').value=dv(p.D);$('fC').value=p.c??'';$('fTb').value=p.tbm??'';$('fDef').value=p.defect;$('fDepth').value=dv(p.depth);$('fExt').value=dv(p.ext);$('fR').value=p.R??'';$('fdA').value=p.dA??'';$('fCls').value=p.cls||'';$('fAz').value=p.az??'';$('fNk').value=p.nk||'';$('fCw').value=p.cw==null?'':+(p.cw*10).toFixed(3);$('fCd').value=dv(p.cd);$('fCl').value=dv(p.cl);$('fVd').value=dv(p.vd);$('fVo').value=dv(p.vo)}
function readForm(){rep={no:$('rNo').value,date:$('rDate').value,proj:$('rProj').value,std:$('rStd').value,eq:$('rEq').value,conc:$('rConc').value};
 return{id:$('fId').value.trim()||'P-NEW',L:lv('fL')??0,D:lv('fD')??0,c:sv('fC')??0,tbm:sv('fTb'),defect:$('fDef').value,depth:lv('fDepth'),ext:lv('fExt'),R:sv('fR'),dA:sv('fdA'),cls:$('fCls').value,az:sv('fAz'),nk:$('fNk').value||null,cw:sv('fCw')==null?null:sv('fCw')/10,cd:lv('fCd'),cl:lv('fCl'),vd:lv('fVd'),vo:lv('fVo')}}
function chips(){$('chips').innerHTML=piles.map((p,i)=>`<button class="chip ${i===sel?'on':''}" data-i="${i}">${esc(p.id)}</button>`).join('');
 document.querySelectorAll('.chip').forEach(b=>b.onclick=()=>{sel=+b.dataset.i;refresh()})}
function results0(){const h=['fId','cTb','cTd','cCe','cB','cDA','cDd','cEx','cChk'].map(k=>`<th>${esc(t(k))}</th>`).join('');
 $('res').innerHTML='<table><thead><tr>'+h+'</tr></thead><tbody>'+piles.map((p,i)=>{const c=calc(p),f=U(),ak=c.ak?' †':'',ae=c.ae?' †':'';
  return`<tr class="${i===sel?'on':''}"><td><b>${esc(p.id)}</b> · ${esc(t(p.defect))}</td><td>${fmt(c.tb,3)}</td><td>${fmt(c.td,3)}</td><td>${c.ce?fmt(c.ce,0)+' ('+fmt(c.dc,1)+'%)':'—'}</td><td>${c.def?fmt(c.k,3)+ak:'1.000'}</td><td>${c.def?fmt(c.dA,1)+ak:'0.0'}</td><td>${c.def?fmt(c.Dd*f,2)+' '+unit+ak:'—'}</td><td>${c.def?fmt(c.ext*f,2)+' '+unit+ae:'—'}</td><td class="${c.w.length?'w':'g'}">${c.w.length?c.w.map(w=>esc(t(w))).join('; '):'✔ '+esc(t('ok'))}</td></tr>`}).join('')+'</tbody></table>'}
function geoTable(){const L=piles.filter(p=>p.defect!=='intact'&&p.depth!=null).map(p=>{const c=calc(p),g=c.geo;if(!g)return'';const f=U(),a=x=>fmt(x*f,unit==='m'?3:2)+' '+unit;let ds;
 if(p.defect==='crack')ds=`w=${fmt(g.cw*10,1)} mm · d=${a(g.cd)} · ℓ=${a(g.cl)}${g.ac?' †':''}`;
 else if(p.defect==='void')ds=`Ø=${a(g.vd)}${g.avd?' †':''} · e=${a(g.vo)}`;
 else if(p.defect==='necking')ds=(g.nk==='one'?t('nkOne')+(g.h!=null?' · h='+a(g.h):''):t('nkAll'))+(g.ank?' †':'')+' · D_def='+a(c.Dd);
 else if(p.defect==='expansion')ds='D_def='+a(c.Dd);else ds='x_d='+a(p.depth);
 const az=(p.defect==='crack'||p.defect==='void'||(p.defect==='necking'&&g.nk==='one'))?fmt(g.az,0)+'°'+(g.aaz?' †':''):'—';
 return`<tr><td><b>${esc(p.id)}</b> · ${esc(t(p.defect))}</td><td>${a(p.depth)}</td><td>${az}</td><td>${esc(ds)}</td></tr>`}).join('');
 return L?`<h3>${esc(t('sG'))}</h3><table><thead><tr><th>${esc(t('fId'))}</th><th>${esc(t('gLv'))}</th><th>${esc(t('gAz'))}</th><th>${esc(t('gSz'))}</th></tr></thead><tbody>${L}</tbody></table>`:''}
function results(){results0();$('res').innerHTML+=geoTable()}
function refresh(){if(sel>=piles.length)sel=Math.max(0,piles.length-1);document.querySelectorAll('.u').forEach(e=>e.textContent=unit);$('log').innerHTML=logs.map(esc).join('<br>')||'—';fillForm();chips();results();build3d()}
/* ---------- 3D model ---------- */
async function init3d(){try{const TH=await import('three'),{OrbitControls}=await import('https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/controls/OrbitControls.js');
 const cv=$('cv'),r=new TH.WebGLRenderer({canvas:cv,antialias:true,alpha:true,preserveDrawingBuffer:true}),sc=new TH.Scene(),cam=new TH.PerspectiveCamera(35,1,.1,500);cam.position.set(26,12,30);
 const ct=new OrbitControls(cam,cv);ct.minDistance=1;ct.enablePan=true;cv.style.touchAction='none';ct.maxDistance=90;sc.add(new TH.HemisphereLight(0xffffff,0x6f8794,2.1));const dl=new TH.DirectionalLight(0xffffff,2);dl.position.set(15,25,18);sc.add(dl);
 const gr=new TH.GridHelper(30,30,0xb7c5cc,0xdbe4e8);gr.position.y=-11.6;sc.add(gr);
 three={TH,r,sc,cam,ct,g:null,draw(){r.render(sc,cam)}};ct.addEventListener('change',three.draw);
 const fit=()=>{const w=$('viewer').clientWidth,h=$('viewer').clientHeight;if(!w||!h)return;r.setPixelRatio(Math.min(devicePixelRatio,2));r.setSize(w,h,false);cam.aspect=w/h;cam.updateProjectionMatrix();three.draw()};
 new ResizeObserver(fit).observe($('viewer'));fit();build3d()}catch(e){console.error(e);$('vm').hidden=false;$('vm').textContent=t('mNo3d')}}
function label(TH,txt,wpx){wpx=wpx||160;const c=document.createElement('canvas');c.width=wpx;c.height=40;const x=c.getContext('2d');x.font='bold '+(wpx>300?18:22)+'px Arial';x.fillStyle='#25414b';x.textAlign='center';x.fillText(txt,wpx/2,28);
 const s=new TH.Sprite(new TH.SpriteMaterial({map:new TH.CanvasTexture(c),transparent:true,depthTest:false}));s.scale.set(wpx/40,1,1);s.renderOrder=5;return s}
function build3d(){if(!three)return;const{TH,sc}=three,p=piles[sel];
 if(three.g){sc.remove(three.g);three.g.traverse(o=>{o.geometry?.dispose();if(o.material){o.material.map?.dispose();o.material.dispose()}})}
 const g=three.g=new TH.Group();sc.add(g);three.focus=null;
 if(!p||!(p.L>0&&p.D>0)){three.draw();return}
 const c=calc(p),ge=c.geo||{},d=p.defect,H=22,yT=11,uc=H/p.L,ex=+$('exg').value||1,R0=Math.max(.05,p.D/2*uc*ex),yOf=x=>yT-x*uc,op=$('vOp').value==='1'?1:.5,A=(ge.az||0)*Math.PI/180;
 $('exv').textContent='×'+ex;
 const pt=(r,ph,x)=>new TH.Vector3(r*Math.cos(ph),yOf(x),r*Math.sin(ph));
 const has=!!(c.def&&p.depth!=null&&c.td!=null),x0=p.depth||0;
 const half=Math.max(c.ext||0,p.L/120)/2,edge=Math.max(half*.5,p.L/300),hwc=Math.max((ge.cw||0)/2,.03/uc),halfA=ge.cl?Math.min(Math.PI,ge.cl/(p.D/2)/2):0,cdU=(ge.cd||0)*uc*ex,sq=Math.sqrt(Math.max(0,c.k??1));
 const bw=x=>{const q=Math.abs(x-x0);return q<=half?1:q<half+edge?.5*(1+Math.cos(Math.PI*(q-half)/edge)):0};
 const inCrack=(x,ph)=>d==='crack'&&Math.abs(x-x0)<=hwc&&Math.abs(Math.atan2(Math.sin(ph-A),Math.cos(ph-A)))<=halfA;
 const rad=(x,ph)=>{if(!has)return R0;
  if(d==='expansion')return R0*(1+(sq-1)*bw(x));
  if(d==='necking'){const w=bw(x);if(ge.nk==='one'&&ge.h!=null){const cs=Math.cos(ph-A);return cs>1e-6?Math.min(R0,Math.max(.02,R0-w*ge.h*uc*ex)/cs):R0}return R0*(1+(sq-1)*w)}
  if(d==='crack')return inCrack(x,ph)?Math.max(.02,R0-cdU):R0;return R0};
 const base=new TH.Color(0x9eafb9),cc=new TH.Color(COL[d]||0x9eafb9);
 const tint=(x,ph)=>{let t=0;if(has){if(d==='crack')t=inCrack(x,ph)?1:0;else if(d==='necking'||d==='expansion')t=bw(x)*.75;if(d==='necking'&&ge.nk==='one'&&Math.cos(ph-A)<=0)t=0}return base.clone().lerp(cc,t)};
 const xsOf=(a,b)=>{const s=new Set();for(let i=0;i<=360;i++)s.add(a+(b-a)*i/360);if(has){const m=d==='crack'?[x0-hwc*1.02,x0-hwc,x0,x0+hwc,x0+hwc*1.02]:[];if(d==='necking'||d==='expansion')for(let i=-40;i<=40;i++)m.push(x0+i/40*(half+edge));m.forEach(v=>{if(v>=a&&v<=b)s.add(v)})}return[...s].sort((u,v)=>u-v)};
 const mat=o=>new TH.MeshStandardMaterial({vertexColors:true,roughness:.85,side:TH.DoubleSide,transparent:o<1,opacity:o,depthWrite:o>=1});
 const S=144,body=(a,b,m,dy)=>{const xs=xsOf(a,b),pos=[],col=[],idx=[];xs.forEach(x=>{for(let j=0;j<=S;j++){const ph=j/S*2*Math.PI,r=Math.max(.02,rad(x,ph)),k2=tint(x,ph);pos.push(r*Math.cos(ph),yOf(x)+dy,r*Math.sin(ph));col.push(k2.r,k2.g,k2.b)}});
  for(let i=0;i<xs.length-1;i++)for(let j=0;j<S;j++){const q=i*(S+1)+j,w=q+S+1;idx.push(q,q+1,w,w,q+1,w+1)}
  const bg=new TH.BufferGeometry();bg.setAttribute('position',new TH.Float32BufferAttribute(pos,3));bg.setAttribute('color',new TH.Float32BufferAttribute(col,3));bg.setIndex(idx);bg.computeVertexNormals();g.add(new TH.Mesh(bg,m));
  for(const x of[a,b]){const dk=new TH.Mesh(new TH.CircleGeometry(Math.max(.02,rad(x,0)),S),new TH.MeshStandardMaterial({color:0xb9c6cd,side:TH.DoubleSide,transparent:m.transparent,opacity:m.opacity,depthWrite:false}));dk.rotation.x=-Math.PI/2;dk.position.y=yOf(x)+dy;g.add(dk)}};
 const brk=d==='broken'&&has;
 if(brk){body(0,x0,mat(op),0);body(x0,p.L,mat(.35),-.8);const dk=new TH.Mesh(new TH.RingGeometry(R0*.05,R0*1.08,64),new TH.MeshStandardMaterial({color:0xc83d46,side:TH.DoubleSide,transparent:true,opacity:.85}));dk.rotation.x=-Math.PI/2;dk.position.y=yOf(x0)-.4;g.add(dk)}else body(0,p.L,mat(op),0);
 if(d==='void'&&has){const rx=Math.max(.03,(ge.vd/2)*uc*ex),ry=Math.max(.03,(ge.vd/2)*uc),v=new TH.Mesh(new TH.SphereGeometry(1,40,28),new TH.MeshStandardMaterial({color:0x16222b,roughness:.5,transparent:true,opacity:.95}));v.scale.set(rx,ry,rx);v.position.copy(pt((ge.vo||0)*uc*ex,A,x0));v.renderOrder=2;g.add(v)}
 const dirA=(d==='crack'||d==='void'||(d==='necking'&&ge.nk==='one'))?A:0;
 if(has){const ring=new TH.Mesh(new TH.TorusGeometry(R0*Math.max(1,sq)+.03,Math.max(.012,R0*.03),8,72),new TH.MeshStandardMaterial({color:COL[d],emissive:COL[d],emissiveIntensity:.25}));ring.rotation.x=Math.PI/2;ring.position.y=yOf(x0)-(brk?.4:0);g.add(ring);
  const u=U(),fx=v=>fmt(v*u,unit==='m'?3:1)+' '+unit;let tx=t(d)+' @ '+fx(x0);
  if(d==='crack')tx=`${t('crack')} w=${fmt(ge.cw*10,1)}mm d=${fx(ge.cd)} ℓ=${fx(ge.cl)} @${fx(x0)}${ge.ac?' †':''}`;
  else if(d==='void')tx=`${t('void')} Ø=${fx(ge.vd)} e=${fx(ge.vo)} @${fx(x0)}${ge.avd?' †':''}`;
  else if(d==='necking')tx=`${t('necking')} ${ge.nk==='one'?t('nkOne')+(ge.h!=null?' h='+fx(ge.h):''):t('nkAll')} D=${fx(c.Dd)} @${fx(x0)}${ge.ank?' †':''}`;
  else if(d==='expansion')tx=`${t('expansion')} D=${fx(c.Dd)} @${fx(x0)}`;
  const an=pt(R0*Math.max(1,sq),dirA,x0),lp=pt(R0+3.6,dirA,x0);lp.y+=.9;g.add(new TH.Line(new TH.BufferGeometry().setFromPoints([an,lp]),new TH.LineBasicMaterial({color:0x4d6773,depthTest:false})));const sp=label(TH,tx,640);sp.position.copy(lp);g.add(sp);
  three.focus={target:new TH.Vector3(0,yOf(x0),0),dir:new TH.Vector3(Math.cos(dirA),.12,Math.sin(dirA)).normalize(),dist:R0*3+1.5,x:x0}}
 for(const dg of[0,90,180,270]){const a=dg*Math.PI/180,e=pt(R0+1.2,a,0);e.y=yT+.05;g.add(new TH.Line(new TH.BufferGeometry().setFromPoints([new TH.Vector3(0,yT+.05,0),e]),new TH.LineBasicMaterial({color:0x7a8f99})));const l=label(TH,dg+'°',90);l.position.set(e.x*1.25,yT+.5,e.z*1.25);g.add(l)}
 const xs=-Math.max(4,R0+2.5);g.add(new TH.Line(new TH.BufferGeometry().setFromPoints([new TH.Vector3(xs,yT,0),new TH.Vector3(xs,yT-H,0)]),new TH.LineBasicMaterial({color:0x4d6773})));
 for(let i=0;i<=5;i++){const y=yT-i*H/5,tk=new TH.Mesh(new TH.BoxGeometry(.6,.05,.05),new TH.MeshBasicMaterial({color:0x4d6773}));tk.position.set(xs,y,0);g.add(tk);const l=label(TH,fmt(p.L*i/5*U(),unit==='m'?2:0)+' '+unit);l.position.set(xs-2.6,y,0);g.add(l)}
 $('vl').innerHTML='<b>'+esc(p.id)+' · '+esc(t(d))+'</b><br>'+(has?'x_d = '+fmt(p.depth*U(),2)+' '+unit+' · β = '+fmt(c.k,3):'β = 1');
 $('lvlv').textContent=fmt(+$('lvl').value/1000*p.L*U(),2)+' '+unit;three.draw()}
function setLevel(){if(!three)return;const p=piles[sel];if(!p||!(p.L>0))return;const x=+$('lvl').value/1000*p.L,y=11-x*22/p.L,dy=y-three.ct.target.y;three.ct.target.y=y;three.cam.position.y+=dy;three.ct.update();$('lvlv').textContent=fmt(x*U(),2)+' '+unit;three.draw()}
function closeUp(){const f=three&&three.focus;if(!f)return;const{cam,ct}=three;ct.target.copy(f.target);cam.position.copy(f.target).addScaledVector(f.dir,f.dist);$('lvl').value=Math.round(f.x/piles[sel].L*1000);ct.update();$('lvlv').textContent=fmt(f.x*U(),2)+' '+unit;three.draw()}
function resetView(){if(!three)return;three.cam.position.set(26,12,30);three.ct.target.set(0,0,0);$('lvl').value=500;three.ct.update();build3d()}
$('lvl').oninput=setLevel;$('vOp').onchange=build3d;$('exg').oninput=build3d;$('bClose').onclick=closeUp;$('bReset').onclick=resetView;
/* ---------- events ---------- */
$('pdfFile').addEventListener('change',async e=>{const f=e.target.files?.[0];if(!f)return;banner('wr',esc(t('mLoad')));
 try{const x=await readPdf(f);if(!x.text||x.text.length<30){banner('er',esc(t('mNoText')));return}
  const r=parseReport(x.text,x.raw);rep={no:r.rep.no||'',date:r.rep.date||'',proj:r.rep.proj||'',std:r.rep.std||'',eq:r.rep.eq||'',conc:r.rep.conc||''};logs=r.log;
  const nf=Object.values(r.rep).filter(Boolean).length;
  if(!r.piles.length){banner('wr','✔ '+esc((lang==='ar'?'تم تحميل الملف: ':'File loaded: ')+f.name+' ('+x.pages+')')+'<br>'+esc(t('mNoP')));refresh();return}
  piles=r.piles;sel=0;refresh();
  const msg=lang==='ar'?`تم تحميل الملف بنجاح: ${f.name} · ${x.pages} صفحات · ${piles.length} ركائز · ${nf}/6 من بيانات التقرير. راجع القيم أدناه قبل الاعتماد.`:`File loaded successfully: ${f.name} · ${x.pages} pages · ${piles.length} piles · ${nf}/6 report fields. Review the values below before use.`;
  banner('ok','✔ '+esc(msg));toast('✔ '+msg);$('s2').scrollIntoView({behavior:'smooth'})}
 catch(err){console.error(err);banner('er',esc(t('mFail')+(err?.message||err)))}finally{e.target.value=''}});
$('bSave').onclick=()=>{piles[sel]=readForm();refresh();toast(t('mSave'))};
$('bAdd').onclick=()=>{piles.push({id:'P-'+String(piles.length+1).padStart(2,'0'),L:2500,D:100,c:4000,tbm:null,defect:'intact',depth:null,ext:null,R:null,dA:null,cls:''});sel=piles.length-1;refresh()};
$('bDel').onclick=()=>{if(piles.length){piles.splice(sel,1);refresh()}};
['rNo','rDate','rProj','rStd','rEq','rConc'].forEach(id=>$(id).onchange=()=>{rep={no:$('rNo').value,date:$('rDate').value,proj:$('rProj').value,std:$('rStd').value,eq:$('rEq').value,conc:$('rConc').value}});
$('selLang').onchange=e=>{lang=e.target.value;i18n();refresh()};$('selUnit').onchange=e=>{unit=e.target.value;i18n();refresh()};
const img=(inp,fn)=>$(inp).onchange=e=>{const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=()=>fn(r.result);r.readAsDataURL(f)};
img('fLogo',u=>{$('logoBox').innerHTML=`<img src="${u}" alt="">`;$('logoBox').dataset.src=u});img('fPhoto',u=>{$('coPhoto').src=u;$('coPhoto').hidden=false});
/* ---------- export ---------- */
function dl(name,blob){const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name;a.click();setTimeout(()=>URL.revokeObjectURL(a.href),2000)}
function snap(){if(!three)return'';three.draw();return three.r.domElement.toDataURL('image/png')}
function printHTML(all){const list=all?piles:[piles[sel]],f=U(),sn=snap();
 const rows=list.map(p=>{const c=calc(p);return`<tr><td>${esc(p.id)}</td><td>${esc(t(p.defect))}</td><td>${fmt(p.L*f)}</td><td>${fmt(p.D*f)}</td><td>${fmt(p.c,0)}</td><td>${fmt(c.tb,3)}</td><td>${fmt(c.td,3)}</td><td>${c.def?fmt(c.k,3)+(c.ak?'†':''):'1'}</td><td>${c.def?fmt(c.dA,1)+(c.ak?'†':''):'0'}</td><td>${c.def?fmt(c.Dd*f)+(c.ak?'†':''):'—'}</td><td>${fmt(p.depth==null?null:p.depth*f)}</td><td>${esc(p.cls)}</td></tr>`}).join('');
 const hd=[t('fId'),t('fDef'),'L ('+unit+')','D ('+unit+')','c (m/s)','t_b (ms)','t_d (ms)','β','ΔA %','D_def ('+unit+')','x_d ('+unit+')',t('fCls')].map(x=>`<th>${esc(x)}</th>`).join('');
 const lo=$('logoBox').dataset.src,ph=$('coPhoto').hidden?'':$('coPhoto').src;
 return`<div class="ph">${lo?`<img class="lo" src="${lo}" alt="">`:''}<div style="flex:1"><h2 style="margin:0">${esc($('coName').value)}</h2><div>${esc(t('s1').replace(/^1 · /,''))}</div></div>${ph?`<img class="lo" src="${ph}" alt="">`:''}</div>
 <table><tr><th>${esc(t('rNo'))}</th><td>${esc(rep.no)}</td><th>${esc(t('rDate'))}</th><td>${esc(rep.date)}</td></tr><tr><th>${esc(t('rProj'))}</th><td>${esc(rep.proj)}</td><th>${esc(t('rStd'))}</th><td>${esc(rep.std)}</td></tr><tr><th>${esc(t('rEq'))}</th><td>${esc(rep.eq)}</td><th>${esc(t('rConc'))}</th><td>${esc(rep.conc)}</td></tr></table>
 <h3>${esc(t('s4'))}</h3><table><thead><tr>${hd}</tr></thead><tbody>${rows}</tbody></table>${sn?`<img class="sn" src="${sn}" alt="3D">`:''}<p>${esc(t('noteRes'))}</p>`}
$('bExp').onclick=()=>{const m=$('selExp').value,base='pile_'+(rep.no||'report').replace(/[^\w-]/g,'_');
 if(m==='0'||m==='1'){$('pa').innerHTML=printHTML(m==='0');setTimeout(()=>window.print(),150)}
 else if(m==='2'){const s=snap();if(!s){toast(t('mNo3d'));return}fetch(s).then(r=>r.blob()).then(b=>dl(piles[sel].id+'_3d.png',b))}
 else if(m==='3'){const L=[['id','defect','L_cm','D_cm','c_ms','t_b_ms','x_d_cm','t_d_ms','beta','dA_pct','D_def_cm','ext_cm','class'].join(',')];
  piles.forEach(p=>{const c=calc(p);L.push([p.id,p.defect,p.L,p.D,p.c,fmt(c.tb,4),p.depth??'',c.td==null?'':fmt(c.td,4),c.def?fmt(c.k,4):1,c.def?fmt(c.dA,2):0,c.def?fmt(c.Dd,2):'',c.ext??'','"'+(p.cls||'').replace(/"/g,'""')+'"'].join(','))});
  dl(base+'.csv',new Blob(['\ufeff'+L.join('\n')],{type:'text/csv'}))}
 else dl(base+'.json',new Blob([JSON.stringify({company:$('coName').value,report:rep,piles:piles.map(p=>({...p,calc:calc(p)}))},null,1)],{type:'application/json'}))};
/* ---------- start ---------- */
piles=SAMPLE;rep={no:'PIT-2026-084',date:'2026-12-13',proj:'',std:'ASTM D5882 / JGJ 106-2014',eq:'',conc:''};logs=['ℹ نموذج توضيحي · sample data'];
i18n();refresh();init3d();
</script>
</body></html>
