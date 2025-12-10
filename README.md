<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Document Upload - FINAL PERFECT (SME starts at 0001)</title>
<script src="https://unpkg.com/dropbox@10.34.0/dist/Dropbox-sdk.min.js"></script>
<style>
    body{font-family:Arial;margin:40px;background:#f9f9f9}
    .box{max-width:950px;margin:auto;background:white;padding:40px;border-radius:15px;box-shadow:0 10px 30px rgba(0,0,0,0.1)}
    h1{text-align:center;color:#2c3e50;margin-bottom:30px}
    label{font-weight:bold;display:block;margin:20px 0 8px;font-size:18px}
    select,input[type=text]{width:100%;padding:14px;font-size:17px;border:1px solid #ccc;border-radius:8px}
    .doc{background:#f0f8ff;padding:25px;margin:25px 0;border-radius:12px;border-left:6px solid #3498db}
    .title{font-weight:bold;font-size:19px;color:#2c3e50;margin-bottom:15px}
    .req{color:red}
    .drop{border:3px dashed #3498db;padding:30px;text-align:center;border-radius:12px;background:#f9fbff;cursor:pointer;transition:0.3s}
    .drop:hover{background:#eef5ff}
    .drop.drag{background:#d4edda;border-color:#27ae60}
    .files{margin-top:15px;font-size:15px;line-height:1.8;color:#333}
    #upload-btn{background:#27ae60;color:white;padding:20px;font-size:22px;border:none;width:100%;margin-top:40px;border-radius:10px;cursor:pointer;font-weight:bold}
    #upload-btn:disabled{background:#95a5a6;cursor:not-allowed}
    #progress-container{margin-top:20px;background:#eee;border-radius:8px;overflow:hidden;display:none}
    #progress-bar{width:0%;height:40px;background:#27ae60;text-align:center;line-height:40px;color:white;font-weight:bold;transition:width 0.4s}
    #msg{margin-top:30px;padding:30px;background:#d4edda;text-align:center;font-size:24px;border-radius:12px;display:none}
    .share-link{margin-top:20px;font-size:18px}
    #search-section{display:none;margin-top:20px}
    #search-number,#search-name{width:100%;padding:14px;font-size:18px;border:2px solid #3498db;border-radius:8px;margin-bottom:10px}
    #search-btn{background:#3498db;color:white;padding:14px;font-size:18px;border:none;width:100%;border-radius:8px;cursor:pointer;font-weight:bold}
    #search-btn:disabled{background:#95a5a6;cursor:not-allowed}
    #error-msg{color:#e74c3c;font-size:16px;margin-top:10px;display:none;text-align:center}
</style>
</head>
<body>

<div class="box">
<h1>Document Upload Portal</h1>

<label>Applicant Type</label>
<select id="applicant-type">
    <option value="">-- Select --</option>
    <option value="SME">SME (Company)</option>
    <option value="INDV">Individual</option>
</select>

<div id="sme-section" style="display:none">
<label>Company Type</label>
<select id="sme-type">
    <option value="">-- Select --</option>
    <option value="Enterprise">Enterprise</option>
    <option value="Sdn Bhd">Sdn Bhd</option>
</select>
</div>

<div id="indv-section" style="display:none">
<label>Individual Type</label>
<select id="indv-type">
    <option value="">-- Select --</option>
    <option value="Business Owner">Business Owner</option>
    <option value="Fixed Salary">Fixed Salary</option>
</select>
</div>

<div id="mode-section" style="display:none;margin-top:20px">
<label>Upload Mode</label>
<select id="upload-mode">
    <option value="">-- Select --</option>
    <option value="new">New Application</option>
    <option value="existing">Add Files to Existing Folder</option>
</select>
</div>

<div id="name-section" style="display:none;margin-top:20px">
<label><span style="color:red">*</span> Client/Company Name <strong>(Required)</strong></label>
<input type="text" id="client-name" placeholder="e.g. Ahmad Bin Ali / ABC Trading Sdn Bhd" required>
</div>

<div id="search-section">
    <input type="text" id="search-number" placeholder="Enter exact number (e.g. 0001 or 10001)">
    <input type="text" id="search-name" placeholder="Enter exact name (e.g. Ahmad Bin Ali)">
    <button id="search-btn">Search & Add Files</button>
    <div id="error-msg"></div>
</div>

<div id="upload-area" style="margin-top:30px"></div>

<div id="progress-container">
    <div id="progress-bar">0%</div>
</div>

<div id="msg"></div>
</div>

<script>
const dbx = new Dropbox.Dropbox({
    accessToken: 'sl.u.AGIDqX5aEF0STkqc57_V-VhuoS9Y51ruHXzEr-lJxQqIOU9-WgcD0Fsj8tRjDPxxvBlNi6Q1gsRyzbUSqAEJ9qvXw4PsV0tTCNNniROqFghFwI6xNs_q3pV6FjOgQHVV3yIKIwVf7YAvNFHFkDAYBwowFyUCB_2AXVBTwUtCSOS8a7g5-plyMxOITapRF_2AtB701zYhlyTc_Qq-axPt_699AoCC5X01zZHVN1T4BDgIOhr-xzV0yqeECRQgo05mCpsK5pbJll3NuD_bInijNXnC-a0jr1i5AMED8Oo6hLnoMZsOG1zkGTkVZMvwq5pj2eMK8wtjeb-QZB8Usm4UDJ1lb9Px9iBd-dKUg5jEYe3zJu3a4SAk06_mugK894y6k3GDYOkjDxT05WiS3VeK94b8LqgyYPfgeRnmI2qYFl-8Pbc8XeDUr0KEFGintCcfFrLgNKT7SevF6yUoU8kJR_u4FIJwQqVDrEv11i92gqrtdaxpjvkGsMJhHCBzlKbPIiaajS12jvMwAnE71vVQFaCo6jM38v7L9LhSL6Fyp1UoeRVSHDIjklMXtoRLZsVobVK_wDfb4WNpRL6G-tzworPMZPsDMO8FW5mxYD_Nj3A9flZfk2XAVefWk2oywFrITU2rcewoThGvHDXhSWLeJSQDqiPljdwqdUm_2otXC1owNatrGD0cfkCzzcujBrWGRdp3AB-5OlgjePltkwzSwYoNwdSDuSBVMw4vviK3e1MMZrXfQytlzHot6L6DSNx04gWSQ3rZljqDXdf08uVl1HQoXuZQlT3M18qlP5pnrTkifHYKyPra_lN3MFCJ5XU1gBF0fY-dYuM-t0sC4nst44K7KF9h42GGphKnwsXRaNdml9LP5k2JSjCRKegsWasL2HjAzy_oH0SqXMkK-x3AQ48mAlMAdCQUCf_VxTL1Y9Xs2qlGBGUnJRHeDzAkY9Ln40dhY5OB3TvNmbvoSVpw6BtJuWF9GL_95CQQUkwdsOKluQlk4sA6dFQArumF0fNeEjiFKmDsglFPIfcAA7ItoULgkuSHVLsmC4TmZMyeHqjKGKDIjmXQlFTO4oxwg9JX_ri3DsudDAdkKWbOC2O4sJwpkEpH0s1sNoUg0hbxunw82HHC988rUpmaIvIbMi6rCkrIc2YBYfpoG_6tLR-pczWzo9Nwbwv1uOe42cMsfgSqtboiunVm3Nrr5FB7S-IKZsjVZ9Sn9wsTSCT8WN4tLGMBWYNroLAMWA_QKINOTbaN_2UaTbigMRMcPRT-hr8pkuTw6HccJ0kBUZ38pFb5pBPZdRaerfP-mHKsfn1FqVXbzfcpRUFtNMZckVFHVdwQh1AMO9zYfOpH9ouZSBSf9NVAcC517qVFqcxwJ5nyvGhmgPraXUJiOPtC6Ozq3eRDHAdGg1jhIxl7F7lCK-a90UMe',
    fetch: window.fetch.bind(window)
});

function clean(s){return s.replace(/[<>:"\/\\|?*()]/g,'').replace(/\s+/g,' ').trim().substring(0,60);}

let currentApp = null;
let existingMain = null;
let isSearchMode = false;
let existingFolderName = '';

// ENTER KEY = SEARCH OR UPLOAD
document.addEventListener('keydown', function(e){
    if(e.key === 'Enter'){
        const uploadBtn = document.getElementById('upload-btn');
        const searchBtn = document.getElementById('search-btn');
        if(uploadBtn && !uploadBtn.disabled){
            uploadBtn.click();
        }else if(searchBtn && !searchBtn.disabled && document.getElementById('search-section').style.display !== 'none'){
            searchBtn.click();
        }
    }
});

document.getElementById('applicant-type').onchange=function(){
    const v=this.value;
    currentApp = v;
    document.getElementById('sme-section').style.display=v==='SME'?'block':'none';
    document.getElementById('indv-section').style.display=v==='INDV'?'block':'none';
    document.getElementById('mode-section').style.display=v?'block':'none';
    document.getElementById('name-section').style.display='none';
    document.getElementById('search-section').style.display='none';
    document.getElementById('upload-area').innerHTML='';
    document.getElementById('msg').style.display='none';
    document.getElementById('progress-container').style.display='none';
    document.getElementById('error-msg').style.display='none';
    existingMain = null;
    isSearchMode = false;
};

document.getElementById('sme-type').onchange=function(){if(this.value)showMode('SME');}
document.getElementById('indv-type').onchange=function(){if(this.value)showMode('INDV');}

function showMode(app){
    currentApp = app;
    document.getElementById('mode-section').style.display='block';
    document.getElementById('upload-mode').value = '';
    document.getElementById('upload-area').innerHTML='';
}

document.getElementById('upload-mode').onchange=function(){
    const v=this.value;
    document.getElementById('name-section').style.display=v==='new'?'block':'none';
    document.getElementById('search-section').style.display=v==='existing'?'block':'none';
    document.getElementById('upload-area').innerHTML='';
    document.getElementById('error-msg').style.display='none';
    existingMain = null;
    isSearchMode = (v === 'existing');

    if(v==='new'){
        build(currentApp);
    }
};

function build(app){
    const area=document.getElementById('upload-area');
    area.innerHTML='';

    if(app==='SME'){
        add(area, '1. CTOS or IRRIS', true);
        add(area, '2. Business Photos', false);
        add(area, '3. Financial Reports', false);
        add(area, '4. Bank Statements', true);
        add(area, '5. Full Set SSM', true);
        add(area, '6. Others', false);
    }else{
        add(area, '1. CTOS Reports', true);
        add(area, '2. EPF Statements', true);
        add(area, '3. Bank Statements', true);
        add(area, '4. Company Payslip', true);
        add(area, '5. LHDN Tax Forms', false);
        add(area, '6. Signature on A4', false);
        add(area, '7. NRIC (Front & Back)', true);
        add(area, '8. Others', false);
    }

    const btn=document.createElement('button');
    btn.id='upload-btn';
    btn.textContent='Upload All to Dropbox';
    btn.onclick=()=>upload(currentApp==='INDV'?'/Client-Docs-IMS/BR-Individual':'/Client-Docs-IMS/BR-SME',currentApp);
    area.appendChild(btn);
}

function add(parent, title, req=false){
    const div=document.createElement('div');
    div.className='doc';
    div.innerHTML=`
        <div class="title">${title} ${req && !isSearchMode ? '<span class="req">(Required)</span>' : ''}</div>
        <div class="drop">
            <p><strong>Click or Drag PDFs Here</strong><br><small>Multiple files allowed</small></p>
            <input type="file" accept=".pdf" multiple style="display:none">
            <div class="files"><em style="color:#999">No files selected</em></div>
        </div>
    `;

    const drop=div.querySelector('.drop');
    const input=div.querySelector('input');
    const list=div.querySelector('.files');

    const update=()=>{list.innerHTML=input.files.length?Array.from(input.files).map(f=>`• ${f.name}`).join('<br>'):'<em style="color:#999">No files selected</em>';};
    drop.onclick=()=>input.click();
    input.onchange=update;
    drop.ondragover=e=>{e.preventDefault();drop.classList.add('drag');};
    drop.ondragleave=()=>{drop.classList.remove('drag');};
    drop.ondrop=e=>{e.preventDefault();drop.classList.remove('drag');input.files=e.dataTransfer.files;update();};

    update();
    parent.appendChild(div);
}

// SEARCH + COMPULSORY NAME
document.getElementById('search-btn').onclick=async function(){
    const numberInput = document.getElementById('search-number').value.trim();
    const nameInput = document.getElementById('search-name').value.trim();
    const btn = this;
    const error = document.getElementById('error-msg');
    btn.disabled = true;
    btn.textContent = 'Searching...';
    error.style.display = 'none';
    document.getElementById('upload-area').innerHTML = '';

    if(!numberInput || !nameInput){
        error.textContent = 'Please provide both number and client/company name';
        error.style.display = 'block';
        btn.disabled = false;
        btn.textContent = 'Search & Add Files';
        return;
    }

    try{
        const root = currentApp==='INDV' ? '/Client-Docs-IMS/BR-Individual' : '/Client-Docs-IMS/BR-SME';
        const prefix = currentApp==='INDV' ? 'IMS-INDV-' : 'IMS-BS9M-';
        const expectedFolder = `${prefix}${numberInput}-${nameInput}`;

        await dbx.filesCreateFolderV2({path: '/Client-Docs-IMS'}).catch(()=>{});
        await dbx.filesCreateFolderV2({path: root}).catch(()=>{});

        const result = await dbx.filesListFolder({path: root});
        const folders = result.result.entries.filter(e => e['.tag'] === 'folder');

        const found = folders.find(f => f.name.toLowerCase() === expectedFolder.toLowerCase());

        if(found){
            existingMain = found.path_lower;
            existingFolderName = found.name;
            error.style.display = 'none';
            isSearchMode = true;
            build(currentApp);
        }else{
            error.textContent = 'Folder not found. Please check number and name.';
            error.style.display = 'block';
        }
    }catch(e){
        error.textContent = 'Search failed. Check connection.';
        error.style.display = 'block';
    }finally{
        btn.disabled = false;
        btn.textContent = 'Search & Add Files';
    }
};

async function upload(root,type){
    const btn=document.getElementById('upload-btn');
    const progressContainer=document.getElementById('progress-container');
    const progressBar=document.getElementById('progress-bar');
    const msg=document.getElementById('msg');

    if(btn.disabled) return;
    btn.disabled=true;
    btn.textContent='Uploading...';

    progressContainer.style.display='block';
    progressBar.style.width='0%';
    progressBar.textContent='0%';
    msg.style.display='none';

    // COMPULSORY NAME CHECK
    const clientName = document.getElementById('client-name')?.value.trim() || '';
    if(!isSearchMode && !clientName){
        alert('Please provide client/company name');
        btn.disabled=false;
        btn.textContent='Upload All to Dropbox';
        progressContainer.style.display='none';
        return;
    }

    try{
        await dbx.filesCreateFolderV2({path:'/Client-Docs-IMS'}).catch(()=>{});
        await dbx.filesCreateFolderV2({path:'/Client-Docs-IMS/BR-SME'}).catch(()=>{});
        await dbx.filesCreateFolderV2({path:'/Client-Docs-IMS/BR-Individual'}).catch(()=>{});

        let main, folderName;
        if(existingMain){
            main = existingMain;
            folderName = existingFolderName;
        }else{
            const name=clean(clientName);
            const suffix=name?`-${name}`:'';
            let list;
            try{ list = await dbx.filesListFolder({path:root}); }catch(e){ list = {result:{entries:[]}}; }
            const prefix = type==='INDV' ? 'IMS-INDV-' : 'IMS-BS9M-';
            const folders=list.result.entries.filter(e=>e['.tag']==='folder' && e.name.startsWith(prefix));
            
            // SME starts from 0001, Individual from 10001
            let maxNum = type==='SME' ? 0 : 10000;
            folders.forEach(f=>{
                const match = f.name.match(/-(\d{4,5})-/);
                if(match){ const n = parseInt(match[1]); if(n > maxNum) maxNum = n; }
            });
            const nextNum = String(maxNum + 1).padStart(4,'0'); // 4 digits for both
            folderName = `${prefix}${nextNum}${suffix}`;
            main = `${root}/${folderName}`;
            await dbx.filesCreateFolderV2({path:main});
        }

        // ALWAYS CREATE ALL SUBFOLDERS
        const subFolders = document.querySelectorAll('.doc');
        for(const doc of subFolders){
            const folderName = doc.querySelector('.title').textContent.replace(/ \(.*\)/,'').trim();
            const sub = `${main}/${folderName}`;
            await dbx.filesCreateFolderV2({path:sub}).catch(()=>{});
        }

        const filesToUpload=[];
        subFolders.forEach(doc=>{
            const input=doc.querySelector('input');
            if(input.files.length>0){
                Array.from(input.files).forEach(f=>{
                    const folderName = doc.querySelector('.title').textContent.replace(/ \(.*\)/,'').trim();
                    filesToUpload.push({file:f, folderName:folderName});
                });
            }
        });

        let done=0;
        if(filesToUpload.length > 0){
            for(const item of filesToUpload){
                const sub=`${main}/${item.folderName}`;
                await dbx.filesUpload({path:`${sub}/${item.file.name}`,contents:item.file,mode:{'.tag':'add'}});
                done++;
                const pct=Math.round((done/filesToUpload.length)*100);
                progressBar.style.width=pct+'%';
                progressBar.textContent=pct+'%';
            }
        }else{
            progressBar.style.width='100%';
            progressBar.textContent='100%';
        }

        let link;
        try{
            const share = await dbx.sharingCreateSharedLinkWithSettings({path:main});
            link = share.result.url.replace('?dl=0','?dl=1');
        }catch(e){
            if(e.error?.error_summary?.includes('shared_link_already_exists')){
                const listShare = await dbx.sharingListSharedLinks({path:main});
                link = listShare.result.links[0].url.replace('?dl=0','?dl=1');
            }else{
                throw e;
            }
        }

        if(isSearchMode){
            msg.innerHTML = `
                <strong style="font-size:28px;color:#27ae60">Successfully added to your client folder!</strong><br><br>
                Folder: <strong style="font-size:24px;color:#2c3e50">${folderName}</strong><br><br>
                <div class="share-link">Dropbox Link:<br>
                <a href="${link}" target="_blank" style="color:#0061ff;font-size:18px">${link}</a></div>
            `;
        }else{
            msg.innerHTML = `
                SUCCESS!<br><br>
                Your folder: <strong style="font-size:28px;color:#e67e22">${folderName}</strong><br><br>
                <div class="share-link">Dropbox Link:<br>
                <a href="${link}" target="_blank" style="color:#0061ff;font-size:18px">${link}</a></div>
            `;
        }
        msg.style.display='block';
    }catch(e){
        alert('Upload failed: '+(e.message||e.error?.error_summary||e));
    }finally{
        btn.disabled=false;
        btn.textContent='Upload All to Dropbox';
        progressContainer.style.display='none';
    }
}
</script>

<div style="text-align:center;margin:60px;padding:30px;background:#27ae60;color:white;border-radius:15px;font-size:22px">
<strong>YOUR FINAL PERFECT BLOCK — SME STARTS AT 0001</strong><br>
SME: IMS-BS9M-0001-Name, IMS-BS9M-0002-Name, …<br>
Folder 1: 1. CTOS or IRRIS<br>
Name compulsory · Enter = Search/Upload · All folders created
</div>
</body>
</html>
