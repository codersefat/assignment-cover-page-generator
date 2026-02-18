<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Professional Cover Page - Balanced Layout</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    <style>
        body { font-family: 'Arial', sans-serif; background: #525659; margin: 0; display: flex; height: 100vh; overflow: hidden; }
        
        /* Sidebar Editor */
        .editor { width: 380px; background: #fff; padding: 20px; overflow-y: auto; box-shadow: 2px 0 15px rgba(0,0,0,0.3); z-index: 10; }
        .editor h2 { font-size: 15px; color: #333; border-bottom: 2px solid #27ae60; padding-bottom: 5px; margin-top: 15px; text-transform: uppercase; }
        label { display: block; font-size: 11px; font-weight: bold; margin-bottom: 3px; color: #555; }
        input { width: 100%; padding: 8px; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; font-size: 13px; margin-bottom: 6px; }
        .download-btn { background: #27ae60; color: white; border: none; padding: 15px; width: 100%; border-radius: 5px; font-weight: bold; cursor: pointer; font-size: 16px; margin-top: 15px; width: 100%; transition: 0.3s; }
        .download-btn:hover { background: #219150; }
        
        /* Preview Pane */
        .preview-pane { flex-grow: 1; overflow: auto; display: flex; justify-content: center; padding: 20px; }
        
        /* A4 Page Styling */
        #cover-page {
            width: 210mm;
            height: 296mm; 
            padding: 10mm;
            background: white;
            box-sizing: border-box;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }

        .outer-border { border: 3.5pt solid #5B0D34; width: 100%; height: 100%; padding: 2pt; box-sizing: border-box; }
        .inner-border { 
            border: 1.5pt solid #5B0D34; width: 100%; height: 100%; padding: 40px; 
            box-sizing: border-box; display: flex; flex-direction: column; align-items: center; position: relative; 
        }

        .uni-name { font-size: 30pt; font-weight: bold; text-align: center; margin-bottom: 15px; line-height: 1.1; }
        .logo-box { height: 110px; margin-bottom: 20px; display: flex; align-items: center; }
        #out-logo { max-height: 110px; max-width: 180px; }
        
        .assign-tag { border: 2.5pt solid #5B0D34; border-radius: 10px; padding: 6px 40px; font-size: 20pt; font-weight: bold; margin-bottom: 25px; }

        /* Course Info */
        .course-details { align-self: flex-start; margin-left: 10%; font-size: 16pt; line-height: 1.8; margin-bottom: auto; width: 85%; }
        .course-details b { display: inline-block; min-width: 0px; }

        /* Info Boxes - Perfectly Centered */
        .box-container { 
            display: flex; 
            justify-content: space-between; 
            width: 100%; 
            gap: 15px; 
            margin-top: auto; 
            margin-bottom: auto; 
        }
        .info-box { border: 2.5pt solid #5B0D34; border-radius: 18px; padding: 20px; width: 48.5%; min-height: 250px; box-sizing: border-box; }
        .box-title { text-align: center; font-weight: bold; font-size: 16pt; text-decoration: underline; margin-bottom: 15px; display: block; }
        
        .info-box p { margin: 10px 0; font-size: 13pt; line-height: 1.4; }
        .info-box p b { font-weight: bold; display: inline-block; min-width: 0px; }

        /* Footer Section */
        .footer-bottom { 
            width: 100%; 
            display: flex; 
            justify-content: space-between; 
            align-items: flex-end; 
            margin-top: auto; 
            margin-bottom: 10px;
            padding: 0 10px;
            box-sizing: border-box;
        }
        .footer-date { font-size: 14pt; text-align: left; }
        .footer-date b { font-weight: bold; }
        .footer-date span { font-weight: normal; }

        .footer-sig { 
            text-align: center; 
            font-size: 13pt; 
            font-weight: bold; 
            border-top: 1.5pt solid #5B0D34; 
            padding-top: 5px; 
            min-width: 200px; 
        }
    </style>
</head>
<body>

    <div class="editor">
        <h2 style="margin-top:0">Header & Logo</h2>
        <input type="text" id="in-uni" value="University Of Scholars" oninput="update()">
        <label>Upload Logo</label>
        <input type="file" id="in-file" accept="image/*">

        <h2>Course Info</h2>
        <label>Assignment No</label>
        <input type="text" id="in-ano" placeholder="" oninput="update()">
        <label>Course Title</label>
        <input type="text" id="in-ctitle" placeholder="" oninput="update()">
        <label>Course Code</label>
        <input type="text" id="in-ccode" placeholder="" oninput="update()">

        <h2>Submitted By (Left)</h2>
        <input type="text" id="in-name" placeholder="Name" oninput="update()">
        <input type="text" id="in-id" placeholder="Student ID" oninput="update()">
        <input type="text" id="in-batch" placeholder="Batch" oninput="update()">
        <input type="text" id="in-sec" placeholder="Section" oninput="update()">
        <input type="text" id="in-prog" value="B.Sc. in CSE" oninput="update()">

        <h2>Submitted To (Right)</h2>
        <input type="text" id="in-tname" placeholder="Teacher's Name" oninput="update()">
        <input type="text" id="in-tdesig" placeholder="Designation" oninput="update()">
        <input type="text" id="in-tdept" placeholder="Department" oninput="update()">
        <input type="text" id="in-tuni" value="IUS" oninput="update()">

        <h2>Bottom Section</h2>
        <label>Submission Date</label>
        <input type="text" id="in-date" value="14 October, 2004" oninput="update()">
        <label>Signature Text</label>
        <input type="text" id="in-sig" value="Teacher's Signature" oninput="update()">

        <button class="download-btn" onclick="makePDF()">Download PDF</button>
    </div>

    <div class="preview-pane">
        <div id="cover-page">
            <div class="outer-border">
                <div class="inner-border">
                    <div class="uni-name" id="out-uni">University Name</div>
                    <div class="logo-box"><img id="out-logo" src="https://via.placeholder.com/150?text=Logo" alt="logo"></div>
                    <div class="assign-tag">ASSIGNMENT</div>
                    
                    <div class="course-details">
                        <b>Assignment No :</b> <span id="out-ano">-</span><br>
                        <b>Course Title :</b> <span id="out-ctitle">-</span><br>
                        <b>Course Code :</b> <span id="out-ccode">-</span>
                    </div>

                    <div class="box-container">
                        <div class="info-box">
                            <span class="box-title">Submitted By:</span>
                            <p><b>Name :</b> <span id="out-name">-</span></p>
                            <p><b>ID No :</b> <span id="out-id">-</span></p>
                            <p><b>Batch :</b> <span id="out-batch">-</span></p>
                            <p><b>Section :</b> <span id="out-sec">-</span></p>
                            <p><b>Program :</b> <span id="out-prog">-</span></p>
                        </div>
                        <div class="info-box">
                            <span class="box-title">Submitted To:</span>
                            <p><b>Name :</b> <span id="out-tname">-</span></p>
                            <p><b>Designation :</b> <span id="out-tdesig">-</span></p>
                            <p><b>Department :</b> <span id="out-tdept">-</span></p>
                            <p><b>University :</b> <span id="out-tuni">-</span></p>
                        </div>
                    </div>

                    <div class="footer-bottom">
                        <div class="footer-date">
                            <b>Date of Submission :</b> <span id="out-date">-</span>
                        </div>
                        <div class="footer-sig" id="out-sig">Teacher's Signature</div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        const fileInput = document.getElementById('in-file');
        const outLogo = document.getElementById('out-logo');

        window.onload = () => {
            const saved = localStorage.getItem('logo-data');
            if(saved) outLogo.src = saved;
            update();
        };

        fileInput.onchange = (e) => {
            const reader = new FileReader();
            reader.onload = () => {
                outLogo.src = reader.result;
                localStorage.setItem('logo-data', reader.result);
            }
            reader.readAsDataURL(e.target.files[0]);
        };

        function update() {
            const ids = ['uni','ano','ccode','ctitle','name','id','batch','sec','prog','tname','tdesig','tdept','tuni','date','sig'];
            ids.forEach(id => {
                const inputVal = document.getElementById('in-'+id).value;
                document.getElementById('out-'+id).innerText = inputVal || "-";
            });
        }

        function makePDF() {
            const element = document.getElementById('cover-page');
            const opt = {
                margin: 0,
                filename: 'Assignment_Cover_Page.pdf',
                image: { type: 'jpeg', quality: 1 },
                html2canvas: { scale: 3, useCORS: true, logging: false },
                jsPDF: { unit: 'mm', format: 'a4', orientation: 'portrait' },
                pagebreak: { mode: 'avoid-all' }
            };
            html2pdf().set(opt).from(element).save();
        }
    </script>
</body>
</html>
