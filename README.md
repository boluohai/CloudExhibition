<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>破浪新程｜现代民船线上展厅 - 嘉兴船文化博物馆</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Microsoft YaHei", system-ui, sans-serif;
        }
        html {
            scroll-behavior: smooth;
        }
        :root {
            --deep-blue: #0f2b48;
            --silver-gray: #e8edf2;
            --light-bg: #f4f7fa;
            --accent-blue: #2367a7;
            --card-shadow: 0 4px 14px rgba(15,43,72,0.12);
        }
        body {
            background-color: var(--light-bg);
            color: #222;
        }
        /* 顶部首屏背景 */
        .hero-banner {
            width: 100%;
            min-height: 100vh;
            background: linear-gradient(rgba(15,43,72,0.72), rgba(15,43,72,0.35)), url("./assets/bg-main.jpg");
            background-size: cover;
            background-position: center;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: #ffffff;
            text-align: center;
            padding: 2rem;
        }
        .hero-banner h1 {
            font-size: 44px;
            margin-bottom: 12px;
        }
        .hero-banner p.subtitle {
            font-size: 20px;
            opacity: 0.92;
        }
        /* 侧边固定导航 */
        .side-nav {
            position: fixed;
            top: 22vh;
            left: 20px;
            background: rgba(255, 255, 255, 0.88);
            border-radius: 12px;
            padding: 20px 14px;
            box-shadow: var(--card-shadow);
            z-index: 100;
            max-width: 120px;
        }
        .side-nav a {
            display: block;
            margin: 11px 0;
            font-size:14px;
            color: var(--deep-blue);
            text-decoration: none;
        }
        .side-nav a:hover {
            color: var(--accent-blue);
            font-weight: bold;
        }
        /* 主内容容器 */
        .container {
            margin-left: 145px;
            max-width: 1240px;
            padding: 60px 40px;
        }
        .section-block {
            margin-bottom: 90px;
        }
        .section-block h2 {
            color: var(--deep-blue);
            border-left:6px solid var(--accent-blue);
            padding-left:12px;
            font-size:28px;
            margin-bottom:22px;
        }
        .preface-box {
            background:#fff;
            padding:28px 32px;
            border-radius:14px;
            box-shadow: var(--card-shadow);
            line-height:1.8;
            font-size:16px;
        }
        /* 展品卡片 */
        .exhibit-card {
            background:#fff;
            border-radius:14px;
            overflow:hidden;
            box-shadow: var(--card-shadow);
            display: grid;
            grid-template-columns: 1fr 1fr;
            margin-bottom:36px;
        }
        .card-img-area {
            background-color:#c7d8e8;
            min-height:330px;
            display:flex;
            align-items:center;
            justify-content:center;
            color:#335070;
        }
        .card-text-area {
            padding:30px;
            line-height:1.7;
        }
        .card-text-area h3 {
            margin-bottom:10px;
            color:var(--deep-blue);
        }
        .param-tip {
            margin-top:14px;
            font-size:13px;
            font-style:italic;
            color:#606060;
        }
        /* 悬浮参数弹窗 */
        .param-hover {
            position:relative;
        }
        .param-hover .param-popup{
            visibility:hidden;
            opacity:0;
            position:absolute;
            left:0;
            top:105%;
            background:#172e49;
            color:#fff;
            padding:12px 16px;
            border-radius:8px;
            font-size:13px;
            z-index:9;
            transition: 0.25s ease;
            min-width:240px;
        }
        .param-hover:hover .param-popup {
            visibility:visible;
            opacity:1;
        }
        footer{
            text-align:center;
            padding:32px;
            color:#666;
            font-size:14px;
        }
        /* 适配手机 */
        @media(max-width: 860px){
            .side-nav {
                display:none;
            }
            .container {
                margin-left:0;
                padding:40px 20px;
            }
            .exhibit-card {
                grid-template-columns:1fr;
            }
            .hero-banner h1 {
                font-size:30px;
            }
        }
    </style>
</head>
<body>
<!--侧边导航-->
<div class="side-nav">
    <a href="#preface">展厅前言</a>
    <a href="#fishing">渔业船舶</a>
    <a href="#cargo">货运船舶</a>
    <a href="#science">科考航天船</a>
    <a href="#highspeed">高速船舶</a>
    <a href="#tour">旅游邮轮</a>
    <a href="#chemical">化学品船</a>
</div>

<!--首屏横幅-->
<section class="hero-banner">
    <h1>破浪新程</h1>
    <p class="subtitle">现代民船线上展厅 · 嘉兴船文化博物馆三楼</p>
</section>

<div class="container">
    <section id="preface" class="section-block">
        <h2>展厅前言</h2>
        <div class="preface-box">
            通江达海，百舸争流，现代民船肩负着联系世界经济和文化交流的重任，也是人类征服和利用大自然的杰作。从国产万吨货轮到远洋科考船、高速水翼船、豪华旅游船舶，见证新中国造船工业一步步追赶、突破的伟大历程。
        </div>
    </section>

    <!--渔业船舶-->
    <section id="fishing" class="section-block">
        <h2>渔业船舶</h2>
        <div class="exhibit-card">
            <div class="card-img-area">【金枪鱼延绳钓船 图片放置：assets/fishing.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>金枪鱼延绳钓船</h3>
                <p>大连辽南造船厂建造，远洋渔业作业船只，奔赴大洋开展金枪鱼捕捞作业。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">
                    船长：55.75米<br>
                    总吨：520吨<br>
                    航速：12节<br>
                    定员：30人
                </div>
            </div>
        </div>
    </section>

    <!--货运船舶-->
    <section id="cargo" class="section-block">
        <h2>货运船舶</h2>
        <div class="exhibit-card">
            <div class="card-img-area">【东风号万吨轮 图片放置：assets/dongfeng.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>“东风”号万吨轮</h3>
                <p>1965年我国完全自主设计、使用国产材料建造的第一艘万吨级远洋货轮，是新中国造船能力里程碑标志。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">建造年份：1965年<br>新中国首艘国产万吨远洋货轮</div>
            </div>
        </div>
    </section>

    <!--科考航天船-->
    <section id="science" class="section-block">
        <h2>科考与航天测量船</h2>
        <div class="exhibit-card">
            <div class="card-img-area">【向阳红10号 图片放置：assets/xiangyanghong10.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>“向阳红10”号科考船</h3>
                <p>大型远洋科学考察船，船上设有24个实验室，为我国极地探索、航空航天事业立下汗马功劳。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">
                    船长：159.1米<br>
                    排水量：12490吨<br>
                    配置：24间科学实验室
                </div>
            </div>
        </div>
        <div class="exhibit-card">
            <div class="card-img-area">【远望号测量船 图片放置：assets/yuanwang.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>“远望”号航天测量船</h3>
                <p>被誉为“海上科学城”，708研究所设计、江南造船厂建造。1980年参与我国洲际运载火箭太平洋测试任务。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">
                    重要任务：1980洲际火箭海上测控<br>
                    称号：海上科学城
                </div>
            </div>
        </div>
    </section>

    <!--高速船舶-->
    <section id="highspeed" class="section-block">
        <h2>高速特种船舶</h2>
        <div class="exhibit-card">
            <div class="card-img-area">【南星号水翼船 图片放置：assets/nanxing.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>“南星”号水翼船</h3>
                <p>1995年求新造船厂联合武汉二船舶设计所研制，全铝深浸自控高速水翼客船，代表国内高速船国际先进水平。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">研制完成：1995‑09<br>材质：全铝合金<br>类型：深浸式自控水翼客船</div>
            </div>
        </div>
        <div class="exhibit-card">
            <div class="card-img-area">【天鹅号地效应船 图片放置：assets/tiane.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>“天鹅”号地效应船</h3>
                <p>1998年中国船舶及海洋工程设计研究院设计，求新造船厂建造，地效应高速航行船舶。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">完工年份：1998年</div>
            </div>
        </div>
        <div class="exhibit-card">
            <div class="card-img-area">【方山80双体船 图片放置：assets/fangshan80.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>“方山80”号双体船</h3>
                <p>日本三井船厂制造半潜式双体客运船。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">
                    船长：35.9米<br>
                    排水量：343吨<br>
                    载客：446人<br>
                    最高航速：27节
                </div>
            </div>
        </div>
    </section>

    <!--旅游邮轮-->
    <section id="tour" class="section-block">
        <h2>旅游与豪华邮轮</h2>
        <div class="exhibit-card">
            <div class="card-img-area">【蓝鲸号旅游船 图片放置：assets/lanjing.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>“蓝鲸”号豪华旅游船</h3>
                <p>长江第四代五星级大型豪华旅游船，内河高端水上旅游载体。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">
                    总长：91.5米｜型宽：14.8米<br>
                    排水量：2004吨<br>
                    航速：32公里/小时<br>
                    载客：246人
                </div>
            </div>
        </div>
        <div class="exhibit-card">
            <div class="card-img-area">【太阳公主号游轮 图片放置：assets/sunprincess.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>“太阳公主”号豪华游轮</h3>
                <p>英国注册五星级远洋豪华游轮。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">
                    总长：261米<br>
                    排水量：77000吨<br>
                    航速：21.4节
                </div>
            </div>
        </div>
        <div class="exhibit-card">
            <div class="card-img-area">【泰坦尼克号 图片放置：assets/titanic.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>“泰坦尼克”号</h3>
                <p>曾经世界最大豪华邮轮，1912年首航撞击冰山沉没，是航海史上著名海难。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">
                    遇难：1912‑04‑15<br>
                    总人数2208人，遇难1513人
                </div>
            </div>
        </div>
    </section>

    <!--化学品船-->
    <section id="chemical" class="section-block">
        <h2>特种化学品船</h2>
        <div class="exhibit-card">
            <div class="card-img-area">【维勒莉号化学品船 图片放置：assets/valerie.jpg】</div>
            <div class="card-text-area param-hover">
                <h3>维勒莉（VALERIE）号化学品船</h3>
                <p>中德联合设计，青山船厂建造；新型耐腐蚀化学品运输船，性能达到世界先进，2002‑12交付。</p>
                <div class="param-tip">鼠标悬浮查看船舶参数</div>
                <div class="param-popup">
                    总长：164.4米｜型宽：23米<br>
                    型深：12.8米<br>
                    航速：15.5节<br>
                    载重：18500吨<br>
                    交付：2002‑12
                </div>
            </div>
        </div>
    </section>
</div>

<footer>
嘉兴船文化博物馆 · 破浪新程现代民船线上展厅｜GitHub Pages静态演示项目
</footer>
</body>
</html>
