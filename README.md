<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f5f5e9">
<title>ROADVIEW｜道路安全影像評估</title>

<script src="https://cdn.jsdelivr.net/npm/onnxruntime-web/dist/ort.min.js"></script>

<style>
:root {
    --green: #254d38;
    --green-light: #dce9dc;
    --green-mid: #66856d;
    --cream: #f5f5e9;
    --paper: #ffffff;
    --ink: #25372d;
    --muted: #718075;
    --line: #dce3d8;
    --soft: #edf1e9;
    --risk-green: #2e7d32;
    --risk-orange: #ef6c00;
    --risk-red: #c62828;
    --risk-gray: #616161;
    --shadow: 0 5px 20px rgba(37,77,56,.06);
}

* {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
    background: var(--cream);
    color: var(--ink);
    font-family: "Consolas", "Cascadia Code", "Microsoft JhengHei", monospace;
    line-height: 1.7;
}

button, input {
    font: inherit;
}

button {
    cursor: pointer;
}

a {
    color: inherit;
    text-decoration: none;
}

.container {
    width: min(1200px, 92%);
    margin: auto;
}

.navbar {
    background: var(--paper);
    border-bottom: 1px solid var(--line);
    position: sticky;
    top: 0;
    z-index: 10;
}

.nav-inner {
    min-height: 68px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}

.logo {
    font-size: 19px;
    font-weight: 900;
    letter-spacing: 2px;
    color: var(--green);
}

.logo span {
    color: var(--green-mid);
    font-size: 11px;
    display: block;
    letter-spacing: 3px;
}

.nav-links {
    display: flex;
    gap: 20px;
    font-size: 12px;
    color: var(--muted);
}

.nav-links a:hover {
    color: var(--green);
}

.hero {
    padding: 65px 0 55px;
}

.eyebrow {
    color: var(--green-mid);
    font-size: 12px;
    letter-spacing: 3px;
    font-weight: bold;
}

.hero h1 {
    font-size: clamp(32px, 6vw, 57px);
    line-height: 1.25;
    margin: 18px 0;
    color: var(--green);
    letter-spacing: -2px;
}

.hero p {
    color: var(--muted);
    max-width: 650px;
    font-size: 14px;
}

.primary-btn {
    display: inline-block;
    margin-top: 22px;
    padding: 13px 24px;
    background: var(--green);
    color: white;
    border: 0;
    border-radius: 5px;
    font-size: 13px;
    transition: .2s;
}

.primary-btn:hover {
    background: #42694e;
    transform: translateY(-2px);
}

.section {
    padding: 28px 0 45px;
}

.section-heading {
    margin-bottom: 22px;
}

.section-heading small {
    color: var(--green-mid);
    letter-spacing: 2px;
}

.section-heading h2 {
    font-size: 24px;
    color: var(--green);
    margin: 5px 0;
}

.section-heading p {
    font-size: 13px;
    color: var(--muted);
}

.card {
    background: var(--paper);
    border: 1px solid var(--line);
    border-radius: 9px;
    padding: 23px;
    box-shadow: var(--shadow);
    transition: .2s;
}

.card:hover {
    border-color: #a9bca9;
}

.grid-4 {
    display: grid;
    grid-template-columns: repeat(4,1fr);
    gap: 15px;
}

.grid-3 {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 15px;
}

.grid-2 {
    display: grid;
    grid-template-columns: repeat(2,1fr);
    gap: 15px;
}

.feature-number {
    color: var(--green-mid);
    font-size: 12px;
}

.feature h3 {
    color: var(--green);
    font-size: 16px;
}

.feature p {
    font-size: 12px;
    color: var(--muted);
}

.legend {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
    font-size: 12px;
    margin-top: 18px;
}

.legend-item {
    display: flex;
    align-items: center;
    gap: 8px;
}

.legend-box {
    width: 18px;
    height: 12px;
    border: 2px solid #00FF00;
}

.legend-dot {
    width: 10px;
    height: 10px;
    background: var(--green);
    border-radius: 50%;
}

.detail {
    width: 100%;
    border-collapse: collapse;
    font-size: 12px;
    margin-top: 12px;
}

.detail th,
.detail td {
    text-align: left;
    padding: 12px 10px;
    border-bottom: 1px solid var(--line);
}

.detail th {
    color: var(--green);
    background: var(--soft);
}

.detail tr:hover td {
    background: #f7faf5;
}

.score-pill {
    display: inline-block;
    padding: 3px 8px;
    border-radius: 4px;
    background: var(--green-light);
    color: var(--green);
    font-weight: bold;
}

.risk-table-wrap {
    overflow-x: auto;
}

.risk-table {
    min-width: 650px;
    width: 100%;
    border-collapse: collapse;
    font-size: 12px;
}

.risk-table th,
.risk-table td {
    padding: 13px;
    border-bottom: 1px solid var(--line);
    text-align: left;
}

.risk-table th {
    color: var(--green);
    background: var(--soft);
}

.warning-box {
    background: #f0f2e9;
    border-left: 4px solid var(--green-mid);
    padding: 18px;
    border-radius: 4px;
    font-size: 12px;
    color: var(--muted);
}

.pipeline {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    flex-wrap: wrap;
}

.pipeline-item {
    background: var(--soft);
    padding: 17px;
    border-radius: 6px;
    text-align: center;
    flex: 1;
    min-width: 130px;
    font-size: 12px;
}

.pipeline-arrow {
    color: var(--green-mid);
}

.test-layout {
    display: grid;
    grid-template-columns: 350px 1fr;
    gap: 18px;
    align-items: start;
}

.upload-area {
    background: var(--soft);
    border: 1px dashed #9bad9b;
    border-radius: 7px;
    padding: 22px;
    text-align: center;
}

.upload-area input {
    width: 100%;
    margin-top: 15px;
    font-size: 12px;
}

input:disabled {
    opacity: .4;
    cursor: not-allowed;
}

#status {
    padding: 12px;
    border-radius: 5px;
    background: var(--soft);
    color: var(--green);
    font-size: 12px;
    margin-top: 15px;
    overflow-wrap: anywhere;
}

#status.error {
    color: white;
    background: #b83232;
}

#status.loading {
    color: #755b16;
    background: #f5edce;
}

#status.success {
    color: white;
    background: var(--green);
}

.canvas-wrap {
    background: #e7ebe3;
    border-radius: 7px;
    padding: 10px;
    text-align: center;
    min-height: 230px;
    display: flex;
    justify-content: center;
    align-items: center;
}

#outputCanvas {
    max-width: 100%;
    max-height: 600px;
    width: auto;
    height: auto;
    display: block;
    border-radius: 4px;
}

.canvas-placeholder {
    color: #718075;
    font-size: 13px;
}

.action-btn {
    width: 100%;
    border: 0;
    background: var(--green);
    color: white;
    padding: 13px;
    border-radius: 5px;
    margin-top: 12px;
    font-size: 13px;
}

.action-btn:hover:not(:disabled) {
    background: #42694e;
}

.action-btn:disabled {
    opacity: .4;
    cursor: not-allowed;
}

#report {
    display: none;
    margin-top: 25px;
}

#report.visible {
    display: block;
    animation: fadeIn .35s ease;
}

.report-header {
    border-bottom: 2px solid var(--green);
    padding-bottom: 15px;
    margin-bottom: 20px;
}

.report-header h2 {
    font-size: 22px;
    color: var(--green);
    margin: 0;
}

.report-header p {
    font-size: 11px;
    color: var(--muted);
}

.report-section {
    margin: 20px 0;
}

.report-section h3 {
    font-size: 14px;
    color: var(--green);
    border-left: 3px solid var(--green-mid);
    padding-left: 10px;
}

.badge {
    display: inline-block;
    color: white;
    padding: 7px 16px;
    border-radius: 4px;
    font-size: 13px;
    font-weight: bold;
}

.report-score {
    font-size: 24px;
    font-weight: bold;
    margin-left: 10px;
}

.advice-list {
    padding-left: 20px;
    font-size: 12px;
    line-height: 2;
}

.report-note {
    background: var(--soft);
    padding: 14px;
    border-radius: 5px;
    color: var(--muted);
    font-size: 11px;
    margin-top: 20px;
}

footer {
    background: var(--green);
    color: white;
    padding: 30px 0;
    text-align: center;
    margin-top: 35px;
}

footer p {
    font-size: 11px;
    opacity: .75;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(8px); }
    to { opacity: 1; transform: translateY(0); }
}

@media(max-width:850px) {
    .grid-4 {
        grid-template-columns: repeat(2,1fr);
    }

    .test-layout {
        grid-template-columns: 1fr;
    }
}

@media(max-width:600px) {
    .nav-links {
        display: none;
    }

    .hero {
        padding: 42px 0;
    }

    .grid-3,
    .grid-2 {
        grid-template-columns: 1fr;
    }

    .grid-4 {
        grid-template-columns: 1fr 1fr;
    }

    .card {
        padding: 16px;
    }

    .detail {
        font-size: 11px;
    }

    .detail th,
    .detail td {
        padding: 9px 6px;
    }

    .report-header h2 {
        font-size: 17px;
    }
}

@media(prefers-reduced-motion:reduce) {
    *, *::before, *::after {
        scroll-behavior: auto !important;
        animation-duration: .01ms !important;
        transition-duration: .01ms !important;
    }
}
</style>
</head>

<body>

<!-- 導覽列 -->
<nav class="navbar">
    <div class="container nav-inner">
        <div class="logo">
            ROADVIEW
            <span>DRIVING SAFETY SYSTEM</span>
        </div>

        <div class="nav-links">
            <a href="#features">AI 功能</a>
            <a href="#standards">評估標準</a>
            <a href="#architecture">系統架構</a>
            <a href="#test">實作測試</a>
        </div>
    </div>
</nav>

<!-- 首頁 -->
<header class="container hero">
    <div class="eyebrow">ROAD SAFETY / AI ANALYSIS</div>

    <h1>
        靜態道路影像<br>
        安全評估系統
    </h1>

    <p>
        以行車記錄器視角為基礎，透過 YOLO26n 人工智慧模型辨識斑馬線，
        結合影像像素分析與評分機制，產生道路硬體危險度評估報告。
    </p>

    <a href="#test" class="primary-btn">開始影像分析 →</a>
</header>

<main class="container">

<!-- AI 功能 -->
<section class="section" id="features">
    <div class="section-heading">
        <small>01 / AI CAPABILITIES</small>
        <h2>核心 AI 辨識能力</h2>
        <p>以斑馬線為核心的四項影像分析能力。</p>
    </div>

    <div class="grid-4">
        <div class="card feature">
            <div class="feature-number">01 / DETECTION</div>
            <h3>斑馬線偵測</h3>
            <p>使用 YOLO26n 偵測街景照片中的斑馬線位置與信心程度。</p>
        </div>

        <div class="card feature">
            <div class="feature-number">02 / PIXEL ANALYSIS</div>
            <h3>標線狀態分析</h3>
            <p>分析框內灰階對比及平均亮度，初步評估標線影像狀態。</p>
        </div>

        <div class="card feature">
            <div class="feature-number">03 / SPATIAL ANALYSIS</div>
            <h3>駕駛視角空間評估</h3>
            <p>依據斑馬線位置及高度，分析影像中的視線盲區與空間壓迫指標。</p>
        </div>

        <div class="card feature">
            <div class="feature-number">04 / REPORT</div>
            <h3>風險分級報告</h3>
            <p>將五項評估指標整合為七分制影像風險評估。</p>
        </div>
    </div>

    <div class="legend">
        <div class="legend-item">
            <span class="legend-box"></span>
            綠色框線：斑馬線位置
        </div>
        <div class="legend-item">
            <span class="legend-dot"></span>
            信心百分比：模型辨識信心程度
        </div>
    </div>
</section>

<!-- 評估標準 -->
<section class="section" id="standards">
    <div class="section-heading">
        <small>02 / EVALUATION STANDARD</small>
        <h2>道路危險度評估標準</h2>
        <p>以下為程式實際採用的預設評分門檻。</p>
    </div>

    <div class="card">
        <table class="detail">
            <thead>
                <tr>
                    <th>評估項目</th>
                    <th>實際數值</th>
                    <th>預設評分標準</th>
                    <th>最高分</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>標線清晰度</td>
                    <td>灰階 P90 - P10</td>
                    <td>≥80：0；≥50：1；<50：2</td>
                    <td>2</td>
                </tr>
                <tr>
                    <td>框內能見度</td>
                    <td>平均灰階</td>
                    <td>70～200：0；40～70 或 200～230：1；其餘：2</td>
                    <td>2</td>
                </tr>
                <tr>
                    <td>完整度</td>
                    <td>框與影像邊界距離</td>
                    <td>任一側小於 2%：1</td>
                    <td>1</td>
                </tr>
                <tr>
                    <td>視線盲區</td>
                    <td>底邊距離比例</td>
                    <td>小於 0.18：1</td>
                    <td>1</td>
                </tr>
                <tr>
                    <td>空間壓迫</td>
                    <td>框高度佔比</td>
                    <td>大於 0.25：1</td>
                    <td>1</td>
                </tr>
            </tbody>
        </table>

        <div style="margin-top:20px">
            <strong style="font-size:13px">風險分級</strong>
            <div class="legend">
                <span class="badge" style="background:#2e7d32">0～1 低風險</span>
                <span class="badge" style="background:#ef6c00">2～3 中風險</span>
                <span class="badge" style="background:#c62828">4～7 高風險</span>
                <span class="badge" style="background:#616161">無法評估</span>
            </div>
        </div>
    </div>
</section>

<!-- 交通風險 -->
<section class="section">
    <div class="section-heading">
        <small>03 / ROAD RISK</small>
        <h2>交通風險與辨識場景</h2>
        <p>本系統僅根據斑馬線偵測框及其像素特徵進行分析。</p>
    </div>

    <div class="card risk-table-wrap">
        <table class="risk-table">
            <thead>
                <tr>
                    <th>風險類別</th>
                    <th>辨識場景</th>
                    <th>偵測方式與結果</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>標線褪色或磨損</td>
                    <td>斑馬線對比不足</td>
                    <td>以框內灰階百分位差初步分析。</td>
                </tr>
                <tr>
                    <td>光線過暗或過曝</td>
                    <td>影像亮度異常</td>
                    <td>使用框內平均灰階評估。</td>
                </tr>
                <tr>
                    <td>斑馬線被切掉或遮住</td>
                    <td>框靠近照片邊緣</td>
                    <td>檢查偵測框與影像四側距離。</td>
                </tr>
                <tr>
                    <td>視線盲區</td>
                    <td>駕駛視角下方區域</td>
                    <td>計算偵測框底邊距離。</td>
                </tr>
                <tr>
                    <td>空間壓迫</td>
                    <td>斑馬線框高度比例</td>
                    <td>計算偵測框高度佔比。</td>
                </tr>
                <tr>
                    <td>綜合分級</td>
                    <td>五項評估結果</td>
                    <td>加總七分制評估分數。</td>
                </tr>
                <tr>
                    <td>未偵測到斑馬線</td>
                    <td>沒有符合門檻的目標</td>
                    <td>顯示無法評估及重拍建議。</td>
                </tr>
            </tbody>
        </table>
    </div>
</section>

<!-- 尚未支援 -->
<section class="section">
    <div class="section-heading">
        <small>04 / LIMITATIONS</small>
        <h2>尚未支援的辨識項目</h2>
        <p>以下項目不屬於目前 YOLO 模型的辨識範圍。</p>
    </div>

    <div class="card">
        <div class="grid-3">
            <div>
                <h3>交通號誌</h3>
                <p style="font-size:12px;color:var(--muted)">紅綠燈號誌及燈號顏色。</p>
            </div>
            <div>
                <h3>道路使用者</h3>
                <p style="font-size:12px;color:var(--muted)">行人與車輛偵測。</p>
            </div>
            <div>
                <h3>交通違規行為</h3>
                <p style="font-size:12px;color:var(--muted)">未禮讓行人、違規停車、機車未戴安全帽。</p>
            </div>
        </div>

        <div class="warning-box" style="margin-top:20px">
            上述功能需要新增對應的訓練類別、標註資料與模型，
            目前系統無法辨識或判定這些交通事件。
        </div>
    </div>
</section>

<!-- 教學架構 -->
<section class="section" id="architecture">
    <div class="section-heading">
        <small>05 / DEVELOPMENT</small>
        <h2>模型訓練與系統架構</h2>
        <p>從資料標註到瀏覽器端模型推論。</p>
    </div>

    <div class="card">
        <div class="pipeline">
            <div class="pipeline-item">
                <strong>01</strong><br>
                Roboflow<br>
                <span style="color:var(--muted)">資料標註</span>
            </div>

            <span class="pipeline-arrow">→</span>

            <div class="pipeline-item">
                <strong>02</strong><br>
                Google Colab<br>
                <span style="color:var(--muted)">YOLO 訓練</span>
            </div>

            <span class="pipeline-arrow">→</span>

            <div class="pipeline-item">
                <strong>03</strong><br>
                ONNX<br>
                <span style="color:var(--muted)">模型轉換</span>
            </div>

            <span class="pipeline-arrow">→</span>

            <div class="pipeline-item">
                <strong>04</strong><br>
                Web Browser<br>
                <span style="color:var(--muted)">前端推論</span>
            </div>
        </div>

        <div class="warning-box" style="margin-top:20px">
            技術人員可修改程式最上方的評估門檻常數，
            調整七分制的影像評估標準。
            網頁顯示的預設數值與程式實際使用的數值一致。
        </div>
    </div>
</section>

<!-- 技術特色 -->
<section class="section">
    <div class="section-heading">
        <small>06 / TECHNOLOGY</small>
        <h2>技術特色</h2>
    </div>

    <div class="grid-3">
        <div class="card">
            <h3>純前端地端推論</h3>
            <p style="font-size:12px;color:var(--muted)">
                使用 ONNX Runtime Web 在瀏覽器執行推論，照片不會被程式上傳至伺服器。
            </p>
        </div>

        <div class="card">
            <h3>YOLO 空間標定</h3>
            <p style="font-size:12px;color:var(--muted)">
                利用 Letterbox、座標還原與 NMS 取得斑馬線位置。
            </p>
        </div>

        <div class="card">
            <h3>像素分析決策引擎</h3>
            <p style="font-size:12px;color:var(--muted)">
                使用灰階直方圖、平均亮度及空間比例計算評估分數。
            </p>
        </div>
    </div>
</section>

<!-- 實作測試 -->
<section class="section" id="test">
    <div class="section-heading">
        <small>07 / LIVE TEST</small>
        <h2>道路影像實作測試</h2>
        <p>上傳街景照片，進行斑馬線偵測與靜態評估。</p>
    </div>

    <div class="card">
        <div class="legend" style="margin-bottom:18px">
            <div class="legend-item">
                <span class="legend-box"></span>
                斑馬線辨識框
            </div>
            <div class="legend-item">
                <span class="legend-dot"></span>
                信心程度
            </div>
        </div>

        <div class="warning-box" style="margin-bottom:20px">
            <strong>拍攝提示</strong><br>
            請使用行車記錄器視角，鏡頭朝前水平拍攝。
            避免俯拍、側拍、逆光及夜間影像。
            請盡量讓斑馬線完整入鏡。
        </div>

        <div class="test-layout">

            <div>
                <div class="upload-area">
                    <div style="font-size:30px">▧</div>
                    <strong>上傳街景照片</strong>
                    <p style="font-size:11px;color:var(--muted)">
                        支援 JPG、PNG、WEBP
                    </p>

                    <input
                        type="file"
                        id="imageInput"
                        accept="image/jpeg,image/png,image/webp"
                        disabled
                    >
                </div>

                <div id="status" class="loading">
                    模型載入中，請稍候...
                </div>

                <button
                    id="analyzeButton"
                    class="action-btn"
                    disabled
                >
                    開始 AI 影像辨識
                </button>

                <div style="font-size:11px;color:var(--muted);margin-top:15px">
                    模型：YOLO26n<br>
                    輸入：640 × 640<br>
                    信心門檻：0.40<br>
                    NMS IoU：0.45
                </div>
            </div>

            <div>
                <div class="canvas-wrap" id="canvasWrap">
                    <div class="canvas-placeholder" id="canvasPlaceholder">
                        尚未載入照片<br>
                        辨識結果將顯示於此
                    </div>

                    <canvas id="outputCanvas" hidden></canvas>
                </div>
            </div>

        </div>

        <!-- 評估報告 -->
        <div id="report">

            <div class="report-header">
                <h2>靜態道路硬體危險度評估報告</h2>
                <p>ROADVIEW / AI IMAGE ANALYSIS REPORT</p>
            </div>

            <div class="report-section">
                <h3>01 / 辨識目標</h3>
                <div id="reportTargets"></div>
            </div>

            <div class="report-section">
                <h3>02 / 風險等級</h3>
                <div id="reportLevel"></div>
            </div>

            <div class="report-section">
                <h3>03 / 指標明細</h3>
                <div id="reportDetail"></div>
            </div>

            <div class="report-section">
                <h3>04 / 系統建議</h3>
                <div id="reportAdvice"></div>
            </div>

            <div class="report-note">
                注意事項：視線盲區與空間壓迫指標僅適用於駕駛視角
                （行車記錄器、鏡頭朝前水平拍攝）。
                本系統門檻為教學示範用，僅供初步參考，
                不能取代實際道路現場勘查。
            </div>

        </div>
    </div>
</section>

</main>

<footer>
    <div class="container">
        <strong>ROADVIEW</strong>
        <p>AI ROAD SAFETY IMAGE ANALYSIS</p>
        <p>YOLO26n · ONNX Runtime Web · JavaScript</p>
        <p>本系統為教育及技術展示用途。</p>
    </div>
</footer>

<script>
"use strict";

/* ==================================================
   01. 全域評估門檻常數
   ================================================== */

const MODEL_PATH = "./best.onnx";

const INPUT_SIZE = 640;

const CONF_THRESHOLD = 0.40;
const NMS_IOU_THRESHOLD = 0.45;

const CLARITY_THRESHOLD_HIGH = 80;
const CLARITY_THRESHOLD_LOW = 50;

const VISIBILITY_LOW = 40;
const VISIBILITY_NORMAL_LOW = 70;
const VISIBILITY_NORMAL_HIGH = 200;
const VISIBILITY_HIGH = 230;

const EDGE_THRESHOLD = 0.02;

const BLIND_ZONE_THRESHOLD = 0.18;
const SPATIAL_PRESSURE_THRESHOLD = 0.25;

const PIXEL_MAX_SIZE = 256;

const RISK_COLORS = {
    low: "#2e7d32",
    medium: "#ef6c00",
    high: "#c62828",
    none: "#616161"
};

/* ==================================================
   02. 全域狀態
   ================================================== */

let session = null;
let selectedFile = null;

const imageInput = document.getElementById("imageInput");
const analyzeButton = document.getElementById("analyzeButton");
const statusElement = document.getElementById("status");

const outputCanvas = document.getElementById("outputCanvas");
const outputCtx = outputCanvas.getContext("2d");

const report = document.getElementById("report");

let currentImage = null;
let currentBoxes = [];

/* ==================================================
   03. 狀態控制
   ================================================== */

function setStatus(message, type = "") {
    statusElement.textContent = message;
    statusElement.className = type;
}

function hideReport() {
    report.classList.remove("visible");
}

function showReport() {
    report.classList.add("visible");
}

function resetReport() {
    hideReport();

    document.getElementById("reportTargets").textContent = "";
    document.getElementById("reportLevel").textContent = "";
    document.getElementById("reportDetail").textContent = "";
    document.getElementById("reportAdvice").textContent = "";
}

/* ==================================================
   04. 模型載入
   ================================================== */

async function loadModel() {

    try {

        setStatus("正在載入 YOLO26n 模型...", "loading");

        if (typeof ort === "undefined") {
            throw new Error("ONNX Runtime Web 載入失敗");
        }

        ort.env.wasm.numThreads = 1;

        session = await ort.InferenceSession.create(
            MODEL_PATH,
            {
                executionProviders: ["wasm"],
                graphOptimizationLevel: "all"
            }
        );

        if (!session.inputNames.includes("images")) {
            throw new Error("模型輸入名稱不是 images");
        }

        imageInput.disabled = false;

        setStatus("模型載入成功，可以上傳照片。", "success");

    } catch (error) {

        console.error(error);

        session = null;

        imageInput.disabled = true;
        analyzeButton.disabled = true;

        setStatus(
            "模型載入失敗：" + error.message,
            "error"
        );
    }
}

/* ==================================================
   05. 檔案選擇
   ================================================== */

imageInput.addEventListener("change", () => {

    selectedFile = imageInput.files[0] || null;

    analyzeButton.disabled = !selectedFile || !session;

    if (selectedFile) {
        setStatus(
            "照片已選取，請開始辨識。",
            ""
        );
    }
});

/* ==================================================
   06. Letterbox 前處理
   ================================================== */

function preprocess(image) {

    const W = image.naturalWidth;
    const H = image.naturalHeight;

    const scale = Math.min(
        INPUT_SIZE / W,
        INPUT_SIZE / H
    );

    const resizedW = Math.round(W * scale);
    const resizedH = Math.round(H * scale);

    const padX = (INPUT_SIZE - resizedW) / 2;
    const padY = (INPUT_SIZE - resizedH) / 2;

    const tempCanvas = document.createElement("canvas");

    tempCanvas.width = INPUT_SIZE;
    tempCanvas.height = INPUT_SIZE;

    const tempCtx = tempCanvas.getContext("2d", {
        willReadFrequently: true
    });

    // RGB(114,114,114) 灰色補邊
    tempCtx.fillStyle = "rgb(114,114,114)";

    tempCtx.fillRect(
        0,
        0,
        INPUT_SIZE,
        INPUT_SIZE
    );

    tempCtx.imageSmoothingEnabled = true;
    tempCtx.imageSmoothingQuality = "high";

    tempCtx.drawImage(
        image,
        0,
        0,
        W,
        H,
        padX,
        padY,
        resizedW,
        resizedH
    );

    const pixels = tempCtx.getImageData(
        0,
        0,
        INPUT_SIZE,
        INPUT_SIZE
    ).data;

    const plane = INPUT_SIZE * INPUT_SIZE;

    const input = new Float32Array(3 * plane);

    // RGB -> CHW
    for (let i = 0; i < plane; i++) {

        input[i] = pixels[i * 4] / 255;

        input[plane + i] =
            pixels[i * 4 + 1] / 255;

        input[2 * plane + i] =
            pixels[i * 4 + 2] / 255;
    }

    return {
        tensor: new ort.Tensor(
            "float32",
            input,
            [1, 3, INPUT_SIZE, INPUT_SIZE]
        ),

        scale,
        padX,
        padY,

        originalW: W,
        originalH: H
    };
}

/* ==================================================
   07. IoU 計算
   ================================================== */

function calculateIoU(a, b) {

    const x1 = Math.max(a.x1, b.x1);
    const y1 = Math.max(a.y1, b.y1);

    const x2 = Math.min(a.x2, b.x2);
    const y2 = Math.min(a.y2, b.y2);

    const intersection =
        Math.max(0, x2 - x1) *
        Math.max(0, y2 - y1);

    const areaA =
        (a.x2 - a.x1) *
        (a.y2 - a.y1);

    const areaB =
        (b.x2 - b.x1) *
        (b.y2 - b.y1);

    const union = areaA + areaB - intersection;

    return union > 0
        ? intersection / union
        : 0;
}

/* ==================================================
   08. NMS
   ================================================== */

function applyNMS(boxes) {

    boxes.sort((a, b) => b.score - a.score);

    const selected = [];

    while (boxes.length > 0) {

        const best = boxes.shift();

        selected.push(best);

        boxes = boxes.filter(box => {
            return calculateIoU(best, box) <=
                NMS_IOU_THRESHOLD;
        });
    }

    return selected;
}

/* ==================================================
   09. YOLO 後處理
   ================================================== */

function postprocess(output, meta) {

    const dims = output.dims;
    const data = output.data;

    if (
        dims.length !== 3 ||
        dims[0] !== 1 ||
        dims[1] < 5 ||
        dims[2] < 1
    ) {
        throw new Error(
            "模型輸出格式錯誤，預期 [1,通道數,候選數]"
        );
    }

    // 從 output.dims 取得維度
    const channels = dims[1];
    const candidateCount = dims[2];

    if (data.length !== channels * candidateCount) {
        throw new Error("模型輸出資料長度與維度不符");
    }

    const boxes = [];

    for (let i = 0; i < candidateCount; i++) {

        // 類別 0 = crosswalk
        const score = data[4 * candidateCount + i];

        if (
            !Number.isFinite(score) ||
            score < CONF_THRESHOLD
        ) {
            continue;
        }

        const cx = data[0 * candidateCount + i];
        const cy = data[1 * candidateCount + i];

        const w = data[2 * candidateCount + i];
        const h = data[3 * candidateCount + i];

        if (
            !Number.isFinite(cx) ||
            !Number.isFinite(cy) ||
            !Number.isFinite(w) ||
            !Number.isFinite(h) ||
            w <= 0 ||
            h <= 0
        ) {
            continue;
        }

        // 還原原圖座標
        let x1 = (
            cx - w / 2 - meta.padX
        ) / meta.scale;

        let y1 = (
            cy - h / 2 - meta.padY
        ) / meta.scale;

        let x2 = (
            cx + w / 2 - meta.padX
        ) / meta.scale;

        let y2 = (
            cy + h / 2 - meta.padY
        ) / meta.scale;

        // 限制原圖範圍
        x1 = Math.max(0, Math.min(meta.originalW, x1));
        y1 = Math.max(0, Math.min(meta.originalH, y1));

        x2 = Math.max(0, Math.min(meta.originalW, x2));
        y2 = Math.max(0, Math.min(meta.originalH, y2));

        if (x2 <= x1 || y2 <= y1) {
            continue;
        }

        boxes.push({
            x1,
            y1,
            x2,
            y2,
            score,
            classId: 0
        });
    }

    return applyNMS(boxes);
}

/* ==================================================
   10. 繪製辨識框
   ================================================== */

function drawResults(image, boxes) {

    const W = image.naturalWidth;
    const H = image.naturalHeight;

    outputCanvas.width = W;
    outputCanvas.height = H;

    outputCanvas.hidden = false;

    document.getElementById("canvasPlaceholder").hidden = true;

    outputCtx.drawImage(image, 0, 0, W, H);

    const lineWidth = Math.max(
        2,
        Math.min(W, H) * 0.004
    );

    const fontSize = Math.max(
        14,
        Math.min(W, H) * 0.025
    );

    outputCtx.lineWidth = lineWidth;
    outputCtx.font = `bold ${fontSize}px monospace`;

    boxes.forEach(box => {

        const x = box.x1;
        const y = box.y1;

        const w = box.x2 - box.x1;
        const h = box.y2 - box.y1;

        // 綠色框線
        outputCtx.strokeStyle = "#00FF00";

        outputCtx.strokeRect(x, y, w, h);

        const label =
            "crosswalk " +
            (box.score * 100).toFixed(1) +
            "%";

        const textWidth =
            outputCtx.measureText(label).width;

        const labelHeight = fontSize + 9;

        const labelY = Math.max(
            labelHeight,
            y
        );

        // 有色底標籤
        outputCtx.fillStyle = "#008000";

        outputCtx.fillRect(
            x,
            labelY - labelHeight,
            textWidth + 12,
            labelHeight
        );

        outputCtx.fillStyle = "#FFFFFF";

        outputCtx.fillText(
            label,
            x + 6,
            labelY - 5
        );
    });
}

/* ==================================================
   11. 原圖裁切與縮圖
   ================================================== */

function extractOriginalCrop(image, box) {

    const x1 = Math.max(0, box.x1);
    const y1 = Math.max(0, box.y1);

    const x2 = Math.min(image.naturalWidth, box.x2);
    const y2 = Math.min(image.naturalHeight, box.y2);

    const cropW = x2 - x1;
    const cropH = y2 - y1;

    if (cropW <= 0 || cropH <= 0) {
        throw new Error("斑馬線裁切區域無效");
    }

    // 最長邊縮小到 256 像素
    const scale = Math.min(
        1,
        PIXEL_MAX_SIZE / Math.max(cropW, cropH)
    );

    const destW = Math.max(1, Math.round(cropW * scale));
    const destH = Math.max(1, Math.round(cropH * scale));

    const cropCanvas = document.createElement("canvas");

    cropCanvas.width = destW;
    cropCanvas.height = destH;

    const cropCtx = cropCanvas.getContext("2d", {
        willReadFrequently: true
    });

    // 直接從原始 image 裁切，不使用 outputCanvas
    cropCtx.drawImage(
        image,
        x1,
        y1,
        cropW,
        cropH,
        0,
        0,
        destW,
        destH
    );

    return {
        canvas: cropCanvas,
        width: destW,
        height: destH
    };
}

/* ==================================================
   12. 灰階直方圖分析
   ================================================== */

function analyzeGrayscale(crop) {

    const ctx = crop.canvas.getContext("2d", {
        willReadFrequently: true
    });

    const imageData = ctx.getImageData(
        0,
        0,
        crop.width,
        crop.height
    );

    const data = imageData.data;

    const histogram = new Uint32Array(256);

    let totalGray = 0;
    let count = 0;

    for (let i = 0; i < data.length; i += 4) {

        const gray = Math.max(
            0,
            Math.min(
                255,
                Math.round(
                    0.299 * data[i] +
                    0.587 * data[i + 1] +
                    0.114 * data[i + 2]
                )
            )
        );

        histogram[gray]++;

        totalGray += gray;
        count++;
    }

    function percentile(p) {

        const target = Math.ceil(count * p);

        let accumulated = 0;

        for (let i = 0; i < 256; i++) {

            accumulated += histogram[i];

            if (accumulated >= target) {
                return i;
            }
        }

        return 255;
    }

    const p10 = percentile(0.10);
    const p90 = percentile(0.90);

    const average = count > 0
        ? totalGray / count
        : 0;

    return {
        p10,
        p90,
        contrast: p90 - p10,
        average,
        pixelCount: count
    };
}

/* ==================================================
   13. 五項評分
   ================================================== */

function evaluateCrosswalk(image, box) {

    const W = image.naturalWidth;
    const H = image.naturalHeight;

    // 直接從原圖取出框內區域
    const crop = extractOriginalCrop(image, box);

    const gray = analyzeGrayscale(crop);

    /* 1. 標線清晰度 */

    let clarityScore;

    if (gray.contrast >= CLARITY_THRESHOLD_HIGH) {
        clarityScore = 0;
    } else if (
        gray.contrast >= CLARITY_THRESHOLD_LOW
    ) {
        clarityScore = 1;
    } else {
        clarityScore = 2;
    }

    /* 2. 框內能見度 */

    let visibilityScore;

    if (
        gray.average >= VISIBILITY_NORMAL_LOW &&
        gray.average <= VISIBILITY_NORMAL_HIGH
    ) {
        visibilityScore = 0;
    } else if (
        (
            gray.average >= VISIBILITY_LOW &&
            gray.average < VISIBILITY_NORMAL_LOW
        ) ||
        (
            gray.average > VISIBILITY_NORMAL_HIGH &&
            gray.average <= VISIBILITY_HIGH
        )
    ) {
        visibilityScore = 1;
    } else {
        visibilityScore = 2;
    }

    /* 3. 完整度 */

    const edgeDistances = {
        左側: box.x1,
        右側: W - box.x2,
        上側: box.y1,
        下側: H - box.y2
    };

    const nearEdges = [];

    if (edgeDistances.左側 < W * EDGE_THRESHOLD) {
        nearEdges.push("左側");
    }

    if (edgeDistances.右側 < W * EDGE_THRESHOLD) {
        nearEdges.push("右側");
    }

    if (edgeDistances.上側 < H * EDGE_THRESHOLD) {
        nearEdges.push("上側");
    }

    if (edgeDistances.下側 < H * EDGE_THRESHOLD) {
        nearEdges.push("下側");
    }

    const completenessScore =
        nearEdges.length > 0 ? 1 : 0;

    /* 4. 視線盲區 */

    const bottomDistance =
        (H - box.y2) / H;

    const blindScore =
        bottomDistance < BLIND_ZONE_THRESHOLD ? 1 : 0;

    /* 5. 空間壓迫 */

    const heightRatio =
        (box.y2 - box.y1) / H;

    const pressureScore =
        heightRatio > SPATIAL_PRESSURE_THRESHOLD ? 1 : 0;

    /* 總分 */

    const totalScore =
        clarityScore +
        visibilityScore +
        completenessScore +
        blindScore +
        pressureScore;

    return {
        clarity: {
            value: gray.contrast,
            p10: gray.p10,
            p90: gray.p90,
            score: clarityScore
        },

        visibility: {
            value: gray.average,
            score: visibilityScore
        },

        completeness: {
            value: nearEdges.length > 0
                ? nearEdges.join("、")
                : "無貼近邊緣",
            score: completenessScore,
            edges: nearEdges
        },

        blind: {
            value: bottomDistance,
            score: blindScore
        },

        pressure: {
            value: heightRatio,
            score: pressureScore
        },

        totalScore
    };
}

/* ==================================================
   14. 風險分級
   ================================================== */

function getRiskLevel(score) {

    if (score <= 1) {
        return {
            name: "低風險",
            color: RISK_COLORS.low,
            key: "low"
        };
    }

    if (score <= 3) {
        return {
            name: "中風險",
            color: RISK_COLORS.medium,
            key: "medium"
        };
    }

    return {
        name: "高風險",
        color: RISK_COLORS.high,
        key: "high"
    };
}

/* ==================================================
   15. 產生系統建議
   ================================================== */

function generateAdvice(result) {

    const advice = [];

    if (result.clarity.score > 0) {

        advice.push(
            "標線清晰度：影像灰階對比不足，建議確認標線是否磨損或褪色，並使用較清晰的照片重新分析。"
        );
    }

    if (result.visibility.score > 0) {

        advice.push(
            "框內能見度：影像亮度偏低或偏高，建議改善拍攝光線，避免夜間、過曝或強烈逆光。"
        );
    }

    if (result.completeness.score > 0) {

        advice.push(
            "完整度：偵測框貼近" +
            result.completeness.edges.join("、") +
            "影像邊緣，建議重新拍攝，讓斑馬線完整入鏡。"
        );
    }

    if (result.blind.score > 0) {

        advice.push(
            "視線盲區：斑馬線框的底邊距離影像下緣較近，建議確認駕駛視角下方的道路可視範圍。"
        );
    }

    if (result.pressure.score > 0) {

        advice.push(
            "空間壓迫：斑馬線框高度佔比偏大，建議確認拍攝距離與駕駛前方道路視野。"
        );
    }

    if (advice.length === 0) {

        advice.push(
            "目前五項影像評估指標均未觸發扣分條件，斑馬線影像狀態良好，但實際通過路口時仍需留意車況及周圍交通環境。"
        );
    }

    return advice;
}

/* ==================================================
   16. 未偵測到斑馬線
   ================================================== */

function renderNoDetectionReport() {

    document.getElementById("reportTargets").textContent =
        "斑馬線偵測數量：0。未找到符合信心門檻的斑馬線。";

    document.getElementById("reportLevel").innerHTML = `
        <span class="badge"
            style="background:${RISK_COLORS.none}">
            無法評估
        </span>
        <span class="report-score">-- / 7</span>
    `;

    document.getElementById("reportDetail").innerHTML = `
        <p style="font-size:12px;color:var(--muted)">
            未偵測到符合信心門檻的斑馬線，因此無法執行框內像素評估。
        </p>
    `;

    document.getElementById("reportAdvice").innerHTML = `
        <ul class="advice-list">
            <li>請確認照片中是否存在斑馬線。</li>
            <li>確認標線是否嚴重磨損、褪色或被遮擋。</li>
            <li>請重新拍攝更清晰、涵蓋完整路口的照片。</li>
            <li>確認照片光線是否正常，避免過暗或過曝。</li>
        </ul>
    `;
}

/* ==================================================
   17. 報告表格
   ================================================== */

function renderReportDetail(result) {

    const rows = [
        [
            "標線清晰度",
            `對比 ${result.clarity.value.toFixed(1)}（P10=${result.clarity.p10}，P90=${result.clarity.p90}）`,
            result.clarity.score,
            2
        ],
        [
            "框內能見度",
            `平均灰階 ${result.visibility.value.toFixed(1)}`,
            result.visibility.score,
            2
        ],
        [
            "完整度",
            result.completeness.value,
            result.completeness.score,
            1
        ],
        [
            "視線盲區",
            `${(result.blind.value * 100).toFixed(1)}%`,
            result.blind.score,
            1
        ],
        [
            "空間壓迫",
            `${(result.pressure.value * 100).toFixed(1)}%`,
            result.pressure.score,
            1
        ]
    ];

    let html = `
        <table class="detail">
            <thead>
                <tr>
                    <th>評估項目</th>
                    <th>實際數值</th>
                    <th>得分</th>
                </tr>
            </thead>
            <tbody>
    `;

    rows.forEach(row => {

        html += `
            <tr>
                <td>${row[0]}</td>
                <td>${row[1]}</td>
                <td>
                    <span class="score-pill">
                        ${row[2]} / ${row[3]}
                    </span>
                </td>
            </tr>
        `;
    });

    html += `
            </tbody>
        </table>
    `;

    document.getElementById("reportDetail").innerHTML = html;
}

/* ==================================================
   18. 報告主要函式
   ================================================== */

function renderReport(image, boxes) {

    if (!boxes.length) {
        renderNoDetectionReport();
        showReport();
        return;
    }

    // 信心最高的一條斑馬線
    const bestBox = boxes.reduce((best, current) => {
        return current.score > best.score
            ? current
            : best;
    });

    const result = evaluateCrosswalk(
        image,
        bestBox
    );

    const risk = getRiskLevel(result.totalScore);

    /* 辨識目標 */

    document.getElementById("reportTargets").innerHTML = `
        <p>
            斑馬線偵測數量：
            <strong>${boxes.length} 條</strong>
        </p>

        <p>
            最高信心度：
            <strong>${(bestBox.score * 100).toFixed(2)}%</strong>
        </p>

        <p style="font-size:11px;color:var(--muted)">
            本次以信心最高的斑馬線進行像素分析與風險評分。
        </p>
    `;

    /* 風險等級 */

    document.getElementById("reportLevel").innerHTML = `
        <span class="badge"
            style="background:${risk.color}">
            ${risk.name}
        </span>

        <span class="report-score">
            總分 ${result.totalScore} / 7
        </span>
    `;

    /* 指標明細 */

    renderReportDetail(result);

    /* 系統建議 */

    const advice = generateAdvice(result);

    document.getElementById("reportAdvice").innerHTML = `
        <ul class="advice-list">
            ${advice.map(item => `<li>${item}</li>`).join("")}
        </ul>
    `;

    showReport();

    return result;
}

/* ==================================================
   19. 開始辨識
   ================================================== */

analyzeButton.addEventListener("click", async () => {

    if (!session || !selectedFile) {
        return;
    }

    analyzeButton.disabled = true;
    imageInput.disabled = true;

    hideReport();

    let objectURL = null;

    try {

        setStatus("正在讀取照片...", "loading");

        objectURL = URL.createObjectURL(selectedFile);

        const image = new Image();

        await new Promise((resolve, reject) => {

            image.onload = resolve;

            image.onerror = () => {
                reject(new Error("照片讀取失敗"));
            };

            image.src = objectURL;
        });

        currentImage = image;

        setStatus("正在進行 YOLO26n 推論...", "loading");

        // 前處理
        const meta = preprocess(image);

        // 推論
        const startTime = performance.now();

        const results = await session.run({
            images: meta.tensor
        });

        const elapsed =
            performance.now() - startTime;

        // 取得第一個輸出 key
        const firstKey = Object.keys(results)[0];

        if (!firstKey) {
            throw new Error("模型沒有輸出結果");
        }

        const output = results[firstKey];

        if (!(output instanceof ort.Tensor)) {
            throw new Error("模型輸出不是有效 Tensor");
        }

        // 後處理
        const boxes = postprocess(output, meta);

        currentBoxes = boxes;

        // 畫框
        drawResults(image, boxes);

        // 報告
        renderReport(image, boxes);

        // 狀態顯示數量
        setStatus(
            `辨識完成！斑馬線偵測數量：${boxes.length} 條｜推論時間：${elapsed.toFixed(1)} ms`,
            "success"
        );

    } catch (error) {

        console.error(error);

        hideReport();

        setStatus(
            "辨識失敗：" + error.message,
            "error"
        );

    } finally {

        // 釋放 Object URL
        if (objectURL) {
            URL.revokeObjectURL(objectURL);
        }

        imageInput.disabled = !session;

        analyzeButton.disabled =
            !session || !selectedFile;
    }

});

/* ==================================================
   20. 啟動系統
   ================================================== */

loadModel();

</script>

</body>
</html>
