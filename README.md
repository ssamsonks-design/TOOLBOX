
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>PUMA Energy PNG - Tool Data Entry</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/jsqr@1.4.0/dist/jsQR.min.js"></script>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif;margin:0}body{background:#eef1f4;color:#222;line-height:1.55}
header{background:#006400;color:#fff;padding:10px 12px;display:flex;align-items:center;gap:10px;position:sticky;top:0;z-index:30;flex-wrap:wrap}
header img{height:42px;background:#fff;padding:3px;border-radius:6px}header b{font-size:17px;line-height:1.1}header span{font-size:11px;color:#ffcc80}
nav{display:flex;gap:6px;flex-wrap:wrap}nav button{color:#fff;background:transparent;border:0;padding:8px 10px;border-radius:20px;font-weight:bold;cursor:pointer;font-size:12px}nav button.active{background:#d32f2f}
.wrap{max-width:1100px;margin:auto;padding:14px}.hero{background:#006400;color:#fff;padding:22px;text-align:center;border-radius:12px}.hero img{width:100%;max-width:320px;background:#fff;padding:10px;border-radius:12px}
.section{background:#fff;padding:18px;border-radius:12px;margin:12px 0;box-shadow:0 1px 5px rgba(0,0,0,.08)}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}.grid3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px}
input,select,textarea{width:100%;padding:11px;margin:5px 0;border:1px solid #ccc;border-radius:8px}label{font-weight:bold;font-size:13px}.small{font-size:12px;color:#666}
.btn{background:#d32f2f;color:#fff;border:0;padding:11px 14px;border-radius:8px;font-weight:bold;cursor:pointer}.btn-g{background:#006400}.btn-b{background:#0b2c4a}.btn-t{background:#00838f}.btn-o{background:#ff7a00}
.hidden{display:none}.thumb{width:100%;max-height:180px;object-fit:cover;border-radius:8px;margin-top:6px}
table{width:100%;border-collapse:collapse;font-size:13px}th,td{border:1px solid #ddd;padding:7px;text-align:left;vertical-align:top}th{background:#006400;color:#fff}
.form-view{border:2px solid #006400;border-radius:12px;overflow:hidden;background:#fff}.form-head{background:#006400;color:#fff;padding:14px;text-align:center}.form-head img{height:50px;background:#fff;padding:4px;border-radius:6px}.form-body{padding:16px}
.scanbox{border:2px dashed #006400;border-radius:12px;padding:14px;text-align:center;background:#f9fff9}
#qrVideo{width:100%;max-height:260px;border-radius:10px;background:#000;display:none}
footer{background:#006400;color:#fff;text-align:center;padding:18px;margin-top:16px}
@media(max-width:800px){.grid2,.grid3{grid-template-columns:1fr}}
</style></head><body>
<header><img src="puma-logo.jpg"><div><b>PUMA Energy<br>PNG Limited</b><br><span>Kokopo • Tool Data Entry • Data Records</span></div>
<nav>
<button class="active" onclick="showPage('home',this)">Home</button>
<button onclick="showPage('form1',this)">📝 Form 1 - Equipment Details</button>
<button onclick="showPage('records',this)">📋 Data Records - Equipment List (<span id="recCount">0</span>)</button>
</nav></header>
<div class="wrap">
<div id="home"><div class="hero"><img src="puma-logo.jpg"><h1>PUMA Energy PNG Limited</h1><p>Tool Data Entry • Scan QR / Price List → Form 1 → Save → Data Records → Form Clears for New Entry</p><br>
<button class="btn" onclick="showPage('form1',document.querySelectorAll('nav button')[1])">📝 New Entry - Form 1 →</button> <button class="btn btn-g" onclick="showPage('records',document.querySelectorAll('nav button')[2])">📋 Data Records →</button></div>
<div class="section"><h3>Flow</h3><p><b>1.</b> Capture Image / Scan QR or Price List → Data goes to Form 1<br><b>2.</b> Check / Edit Name, Price, Qty, Asset Number<br><b>3.</b> SAVE → Transfers to Data Records → Equipment List<br><b>4.</b> Form 1 auto-clears → Ready for next tool</p></div></div>

<!-- FORM 1 -->
<div id="form1" class="hidden"><div class="section"><h2>📝 FORM 1 - Equipment Details</h2><p class="small">Company: <b>PUMA Energy PNG Limited</b></p>

<!-- 1. CAPTURE + SCAN -->
<div class="scanbox"><h3>1. Capture Image and Scan QR Code OR Price List → Transfer Data to Form 1</h3><p class="small">Choose ONE: Live QR Scan, QR Photo, or Price List Photo. Scanned data fills the fields below automatically.</p><br>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<button class="btn btn-g" onclick="startQR()" style="flex:1">📷 LIVE QR SCAN - Open Camera</button>
<button class="btn btn-b" onclick="stopQR()" style="flex:1">⏹️ Stop QR Camera</button>
</div>
<video id="qrVideo" playsinline></video><canvas id="qrCanvas" style="display:none"></canvas><p id="qrStatus" class="small" style="margin-top:6px"></p>
<div style="display:flex;gap:8px;margin-top:10px">
<label style="flex:1;background:#006400;color:#fff;padding:12px;border-radius:8px;cursor:pointer;text-align:center">📷 QR PHOTO - Scan QR from Photo<input type="file" accept="image/*" capture="environment" style="display:none" onchange="scanQRPhoto(this)"></label>
<label style="flex:1;background:#d32f2f;color:#fff;padding:12px;border-radius:8px;cursor:pointer;text-align:center">🧾 PRICE LIST PHOTO - Scan Price List<input type="file" accept="image/*" style="display:none" onchange="scanPriceList(this)"></label>
</div>
<img id="scanPreview" class="thumb" style="display:none">
<p id="scanStatus2" class="small" style="margin-top:6px"></p>
<textarea id="scanText" rows="3" placeholder="Scanned QR / Price List text will appear here..." style="display:none"></textarea>
<button class="btn btn-t" id="applyScanBtn" style="display:none;width:100%;margin-top:6px" onclick="applyScan()">✅ Apply Scanned Data To Form 1 ↓</button>
</div><br>

<!-- 2. CAPTURE FIELDS -->
<h3>2. Capture: Name, Price, Qty, Asset Number - Manual Entry</h3>
<div class="grid2"><div><label>Equipment / Tool Name *</label><input id="fName" placeholder="e.g. Combination Spanner 17mm"></div>
<div><label>Asset Number *</label><input id="fAsset" placeholder="e.g. PUMA-TOOL-001"></div></div>
<div class="grid3"><div><label>Price (K) *</label><input id="fPrice" type="number" min="0" step="0.01" placeholder="Price K" oninput="calcTotal()"></div>
<div><label>Qty *</label><input id="fQty" type="number" min="1" value="1" oninput="calcTotal()"></div>
<div><label>Total (K) - Auto</label><input id="fTotal" readonly style="background:#e8f5e9;font-weight:bold"></div></div>
<div class="grid2"><div><label>Category / Size (Optional)</label><input id="fCat" placeholder="e.g. Spanner / 17mm / 12&quot;"></div>
<div><label>Date</label><input id="fDate" type="date"></div></div>
<label>Equipment Photo - Inside Record (Optional)</label><input type="file" accept="image/*" capture="environment" onchange="loadPhoto(this)"><img id="fPhoto" class="thumb" style="display:none">
<br>
<button class="btn btn-g" onclick="saveEntry()" style="width:100%">✅ SAVE → Transfer to Data Records + Clear Form for New Entry</button>
<button class="btn btn-b" onclick="clearForm1(true)" style="width:100%;margin-top:8px">Clear Form Manually</button>
</div></div>

<!-- DATA RECORDS -->
<div id="records" class="hidden"><div class="section"><h2>📋 DATA RECORDS - Equipment List</h2>
<p class="small">All Data Transfered from Form 1 is stored here. This is your Database.</p><br>
<div class="grid2"><div><label>Search - Name / Asset No / Category</label><input id="searchRec" placeholder="Search e.g. Spanner, PUMA-TOOL-001..." oninput="renderRecords()"></div>
<div><label>Filter by Category</label><input id="filterRec" placeholder="Filter e.g. Spanner" oninput="renderRecords()"></div></div>
<div style="display:flex;gap:8px;flex-wrap:wrap;margin:10px 0">
<button class="btn" onclick="selectAllRec(true)">✅ Select All</button><button class="btn btn-b" onclick="selectAllRec(false)">Clear</button>
<button class="btn btn-g" onclick="exportRecordsPDF()">🖨️ Print / Export Selected to PDF - Exactly Like Form</button>
<button class="btn btn-t" onclick="exportRecordsExcel()">📊 Export to Excel (CSV)</button>
<button class="btn" onclick="sendRecordsEmail()">📧 SEND BY EMAIL - Samson.Savakumai@gmail.com</button>
<button class="btn btn-b" onclick="clearAllRecords()" style="background:#607d8b">Clear All Records</button>
</div>
<div id="recTable"></div><br><div id="recCards"></div>
</div></div>
</div>
<div id="printArea" style="display:none"></div><div id="pdfTemp" style="position:absolute;left:-9999px;top:0;width:780px;background:#fff;padding:10px"></div>
<footer><img src="puma-logo.jpg" style="height:34px;background:#fff;padding:3px;border-radius:6px"><br><b>PUMA Energy PNG Limited</b><br>Kokopo, PNG • Tool Data Entry • © 2026</footer>
<script>
let records=JSON.parse(localStorage.getItem("puma_data_records_v12"))||[];
let scanned={name:"",price:"",qty:"",asset:"",cat:""};
let photoData="";
document.getElementById("fDate").value=new Date().toISOString().slice(0,10);
function calcTotal(){let p=+fPrice.value||0,q=+fQty.value||0;fTotal.value=(p*q).toFixed(2);}
calcTotal();
function showPage(id,btn){["home","form1","records"].forEach(x=>document.getElementById(x).classList.add("hidden"));document.getElementById(id).classList.remove("hidden");document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));if(btn)btn.classList.add("active");if(id==="records")renderRecords();window.scrollTo(0,0);}
function loadPhoto(inp){let f=inp.files[0];if(!f)return;let r=new FileReader();r.onload=e=>{photoData=e.target.result;let im=document.getElementById("fPhoto");im.src=photoData;im.style.display="block";};r.readAsDataURL(f);}
// --- QR LIVE ---
let qrStream=null,qrRunning=false;
async function startQR(){try{qrStream=await navigator.mediaDevices.getUserMedia({video:{facingMode:"environment"}});let v=document.getElementById("qrVideo");v.srcObject=qrStream;v.style.display="block";v.play();qrRunning=true;document.getElementById("qrStatus").innerText="📷 Point camera at QR Code... Scanning...";requestAnimationFrame(scanQRFrame);}catch(e){document.getElementById("qrStatus").innerText="⚠️ Camera blocked. Use QR PHOTO button instead. "+e.message;}}
function stopQR(){qrRunning=false;if(qrStream)qrStream.getTracks().forEach(t=>t.stop());document.getElementById("qrVideo").style.display="none";document.getElementById("qrStatus").innerText="QR Camera stopped.";}
function scanQRFrame(){if(!qrRunning)return;let v=document.getElementById("qrVideo");if(v.readyState===v.HAVE_ENOUGH_DATA){let c=document.getElementById("qrCanvas");c.width=v.videoWidth;c.height=v.videoHeight;let ctx=c.getContext("2d");ctx.drawImage(v,0,0,c.width,c.height);let img=ctx.getImageData(0,0,c.width,c.height);let code=jsQR(img.data,c.width,c.height);if(code){handleQRText(code.data);stopQR();return;}}requestAnimationFrame(scanQRFrame);}
function handleQRText(txt){document.getElementById("scanText").value=txt;document.getElementById("scanText").style.display="block";document.getElementById("qrStatus").innerText="✅ QR Scanned! Click Apply to Form 1.";document.getElementById("applyScanBtn").style.display="block";parseScanned(txt);}
// --- QR PHOTO ---
function scanQRPhoto(inp){let f=inp.files[0];if(!f)return;let url=URL.createObjectURL(f);let im=document.getElementById("scanPreview");im.src=url;im.style.display="block";let img=new Image();img.onload=()=>{let c=document.createElement("canvas");c.width=img.width;c.height=img.height;let ctx=c.getContext("2d");ctx.drawImage(img,0,0);let data=ctx.getImageData(0,0,c.width,c.height);let code=jsQR(data.data,c.width,c.height);if(code){handleQRText(code.data);}else{document.getElementById("scanStatus2").innerText="⚠️ No QR found in photo. Trying Price List OCR...";scanPriceList(inp);}};img.src=url;}
// --- PRICE LIST OCR ---
async function scanPriceList(inp){let f=inp.files[0];if(!f)return;let url=URL.createObjectURL(f);let im=document.getElementById("scanPreview");im.src=url;im.style.display="block";document.getElementById("scanStatus2").innerText="⏳ Scanning Price List... Please wait 5-15 seconds...";document.getElementById("scanText").style.display="none";document.getElementById("applyScanBtn").style.display="none";
try{let res=await Tesseract.recognize(url,"eng");let txt=res.data.text||"";document.getElementById("scanText").value=txt;document.getElementById("scanText").style.display="block";document.getElementById("scanStatus2").innerText="✅ Price List Scanned! Click Apply to Form 1.";document.getElementById("applyScanBtn").style.display="block";parseScanned(txt);}catch(e){document.getElementById("scanStatus2").innerText="⚠️ Scan failed. Type manually. "+e.message;}}
function parseScanned(txt){let t=txt.trim();scanned={name:"",price:"",qty:"",asset:"",cat:""};
// Try formats: Name|Price|Qty|Asset  OR  Name, Price, Qty  OR  JSON  OR  lines
try{let j=JSON.parse(t);scanned.name=j.name||j.Name||j.tool||"";scanned.price=j.price||j.Price||j.cost||"";scanned.qty=j.qty||j.Qty||j.quantity||"";scanned.asset=j.asset||j.Asset||j.assetNo||"";scanned.cat=j.category||j.size||"";if(scanned.name){document.getElementById("scanStatus2").innerText+="\nDetected JSON → "+scanned.name;return;}}catch(e){}
let parts=t.split(/[|\n,;]/).map(s=>s.trim()).filter(Boolean);
if(parts.length>=2){scanned.name=parts[0];}
let priceM=t.match(/(?:K|PGK|\$)\s*([\d,]+\.\d{2}|[\d,]+)|price[:\s]*([\d.]+)/i);if(priceM)scanned.price=(priceM[1]||priceM[2]).replace(/,/g,"");
let qtyM=t.match(/qty[:\s]*(\d+)|quantity[:\s]*(\d+)|x\s*(\d+)/i);if(qtyM)scanned.qty=qtyM[1]||qtyM[2]||qtyM[3];
let assetM=t.match(/(PUMA-[A-Z0-9-]+|AST-[A-Z0-9-]+|Asset[:\s]*([A-Z0-9-]+))/i);if(assetM)scanned.asset=assetM[2]||assetM[1];
if(!scanned.name&&parts.length)scanned.name=parts[0];
if(!scanned.cat){let sz=t.match(/(\d+\s?mm|\d+\s?\"|\d+-\d+)/i);if(sz)scanned.cat=sz[0];}
document.getElementById("scanStatus2").innerText+=`\nDetected → Name: ${scanned.name||"-"} | Price: K ${scanned.price||"-"} | Qty: ${scanned.qty||"-"} | Asset: ${scanned.asset||"-"}`;}
function applyScan(){let txt=document.getElementById("scanText").value;if(txt)parseScanned(txt);if(scanned.name)fName.value=scanned.name;if(scanned.price)fPrice.value=scanned.price;if(scanned.qty)fQty.value=scanned.qty;if(scanned.asset)fAsset.value=scanned.asset;if(scanned.cat)fCat.value=scanned.cat;calcTotal();alert("✅ Scanned Data Transferred to Form 1! Check and edit if needed, then SAVE.");}
// --- SAVE + CLEAR ---
function saveEntry(){if(!fName.value||!fPrice.value||!fQty.value||!fAsset.value)return alert("Fill Name + Price + Qty + Asset Number");let rec={id:Date.now(),name:fName.value,asset:fAsset.value,price:+fPrice.value,qty:+fQty.value,total:(+fPrice.value)*(+fQty.value),cat:fCat.value,date:fDate.value,photo:photoData,added:new Date().toLocaleString()};records.unshift(rec);localStorage.setItem("puma_data_records_v12",JSON.stringify(records));alert("✅ Saved! Transferred to Data Records → Equipment List\n\nForm 1 will now CLEAR for new entry.");clearForm1(false);showPage("records",document.querySelectorAll("nav button")[2]);}
function clearForm1(showAlert){fName.value="";fAsset.value="";fPrice.value="";fQty.value=1;fCat.value="";fTotal.value="0.00";photoData="";document.getElementById("fPhoto").style.display="none";document.getElementById("scanPreview").style.display="none";document.getElementById("scanText").style.display="none";document.getElementById("applyScanBtn").style.display="none";document.getElementById("scanStatus2").innerText="";document.getElementById("qrStatus").innerText="";fDate.value=new Date().toISOString().slice(0,10);if(showAlert)alert("✅ Form 1 Cleared - Ready for New Entry");fName.focus();}
// --- RECORDS ---
function recordFormHTML(list,title){return `<div class="form-view"><div class="form-head"><img src="puma-logo.jpg"><br><b>PUMA Energy PNG Limited</b><br><span>DATA RECORDS - EQUIPMENT LIST</span><br><small>${title||"All Equipment"} | Generated: ${new Date().toLocaleString()} | Kokopo, PNG</small></div><div class="form-body">
<table><tr><th>No</th><th>Equipment Name</th><th>Asset Number</th><th>Category / Size</th><th>Price (K)</th><th>Qty</th><th>Total (K)</th><th>Date</th></tr>
${list.map((r,i)=>`<tr><td>${i+1}</td><td>${r.name}</td><td>${r.asset}</td><td>${r.cat||"-"}</td><td>K ${(+r.price).toFixed(2)}</td><td>${r.qty}</td><td>K ${(+r.total).toFixed(2)}</td><td>${r.date}</td></tr>`).join("")}</table>
<br><table><tr><th>Total Qty</th><th>Grand Total (K)</th></tr><tr><td>${list.reduce((s,r)=>s+r.qty,0)} pcs</td><td>K ${list.reduce((s,r)=>s+r.total,0).toFixed(2)}</td></tr></table>
${list.some(r=>r.photo)?`<h3 style="margin:12px 0">Equipment Photos</h3><table><tr>${list.filter(r=>r.photo).slice(0,4).map(r=>`<td><b>${r.name}</b><br><img src="${r.photo}" style="width:100%;max-height:150px;object-fit:cover"></td>`).join("")}</tr></table>`:""}
<p class="small" style="text-align:center;margin-top:10px">--- End of Data Records --- • PUMA Energy PNG Limited</p></div></div>`;}
function renderRecords(){document.getElementById("recCount").innerText=records.length;let q=(searchRec.value||"").toLowerCase(),f=(filterRec.value||"").toLowerCase();let list=records.filter(r=>(!q||(r.name+" "+r.asset+" "+r.cat).toLowerCase().includes(q))&&(!f||(r.cat||"").toLowerCase().includes(f)));if(!list.length){document.getElementById("recTable").innerHTML="<p>No records yet. Add an entry in Form 1.</p>";document.getElementById("recCards").innerHTML="";return;}
document.getElementById("recTable").innerHTML=`<table><tr><th>✅</th><th>Name</th><th>Asset No</th><th>Price (K)</th><th>Qty</th><th>Total (K)</th><th></th></tr>`+list.map(r=>{let idx=records.indexOf(r);return `<tr><td><input type="checkbox" class="recBox" value="${idx}" style="width:20px" checked></td><td>${r.name}</td><td>${r.asset}</td><td>K ${(+r.price).toFixed(2)}</td><td>${r.qty}</td><td>K ${(+r.total).toFixed(2)}</td><td><button class="btn btn-b" onclick="delRec(${idx})" style="padding:6px 8px">Delete</button></td></tr>`}).join("")+`</table>`;
document.getElementById("recCards").innerHTML=recordFormHTML(list,"Equipment List");}
function delRec(i){if(confirm("Delete this record?")){records.splice(i,1);localStorage.setItem("puma_data_records_v12",JSON.stringify(records));renderRecords();}}
function clearAllRecords(){if(confirm("Clear ALL Data Records?")){records=[];localStorage.removeItem("puma_data_records_v12");renderRecords();}}
function selectAllRec(v){document.querySelectorAll(".recBox").forEach(b=>b.checked=v);}
function getSelectedRec(){return [...document.querySelectorAll(".recBox:checked")].map(b=>records[+b.value]);}
async function makePDF(html,filename){let el=document.getElementById("pdfTemp");el.innerHTML=html;let opt={margin:8,filename,html2canvas:{scale:2,useCORS:true},jsPDF:{unit:"mm",format:"a4",orientation:"landscape"}};let blob=await html2pdf().set(opt).from(el).outputPdf("blob");return blob;}
async function exportRecordsPDF(){let sel=getSelectedRec();if(!sel.length)return alert("Tick at least 1");let blob=await makePDF(recordFormHTML(sel,"Selected Equipment List"),"PUMA-Data-Records.pdf");let a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="PUMA-Data-Records.pdf";a.click();alert("✅ PDF Downloaded - Exactly Like Form");}
function exportRecordsExcel(){let sel=getSelectedRec();if(!sel.length)return alert("Tick at least 1");let csv="Equipment Name,Asset Number,Category / Size,Price (K),Qty,Total (K),Date\n"+sel.map(r=>`"${r.name}","${r.asset}","${r.cat||""}",${r.price},${r.qty},${r.total},"${r.date}"`).join("\n");let a=document.createElement("a");a.href=URL.createObjectURL(new Blob([csv],{type:"text/csv"}));a.download="PUMA-Data-Records.csv";a.click();}
async function sendRecordsEmail(){let sel=getSelectedRec();if(!sel.length)return alert("Tick at least 1");let blob=await makePDF(recordFormHTML(sel,"Selected Equipment List"),"PUMA-Data-Records.pdf");let file=new File([blob],"PUMA-Data-Records.pdf",{type:"application/pdf"});if(navigator.share&&navigator.canShare&&navigator.canShare({files:[file]})){await navigator.share({title:"PUMA Data Records",text:"PUMA Energy PNG Limited - Data Records / Equipment List PDF attached",files:[file]});return;}let a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="PUMA-Data-Records.pdf";a.click();window.open("mailto:Samson.Savakumai@gmail.com?subject="+encodeURIComponent("Data Records - Equipment List - PUMA")+"&body="+encodeURIComponent("Equipment List attached as PDF - see downloaded file."),"_blank");}
renderRecords();
</script></body></html>
