[Uploading index.html…]()
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Alpha Gold — Đồng hành giao dịch vàng chỉ số cùng chuyên gia</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,wght@0,400;0,500;0,600;1,500&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#1b160f; --ink-soft:#4a4030; --gold:#c6992b; --gold-light:#e8c877;
  --cream:#f4efe2; --paper:#faf7f1; --line:rgba(27,22,15,.14); --line-dark:rgba(244,239,227,.18);
  --navy:#25405f; --navy-light:#345a82;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
*{box-sizing:inherit; margin:0; padding:0;}
html{scroll-padding-top:env(safe-area-inset-top,0px); scroll-behavior:smooth;}
body{font-family:'Inter',-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif; color:var(--ink); background:var(--paper); line-height:1.6; -webkit-font-smoothing:antialiased;}
h1,h2{font-family:'Fraunces',Georgia,'Times New Roman',serif; font-weight:500; line-height:1.15; color:inherit;}
.wrap{max-width:760px; margin:0 auto; padding:0 24px;}
img,svg{max-width:100%;}
.btn{display:inline-block; padding:14px 30px; border-radius:6px; font-weight:600; font-size:.95rem; text-decoration:none; transition:opacity .15s ease;}
.btn:hover{opacity:.88;}
.btn-primary{background:var(--navy); color:#fff;}
.btn-ghost{border:1px solid var(--line-dark); color:var(--cream); background:transparent; padding:9px 20px; font-size:.85rem; border-radius:6px; text-decoration:none;}

.btn-row{display:flex; gap:14px; flex-wrap:wrap; margin-top:6px;}
.btn-row-center{justify-content:center; margin-top:0;}
.contact-email{margin-top:22px; font-size:.9rem; color:rgba(244,239,227,.75);}
.contact-email a{color:var(--gold-light);}
footer a{color:inherit; text-decoration:underline;}

.promo{background:var(--gold); color:var(--ink); text-align:center; font-size:.8rem; padding:9px 16px; letter-spacing:.01em;}
.nav{background:var(--ink); padding:18px 0;}
.nav .wrap{display:flex; align-items:center; justify-content:space-between; max-width:1080px;}
.logo{font-family:'Fraunces',serif; font-size:1.3rem; color:var(--gold-light); letter-spacing:.02em;}

.hero{background:linear-gradient(160deg,#2a2113 0%, var(--ink) 65%); color:var(--paper); padding:80px 0 76px; position:relative; overflow:hidden;}
.hero::after{content:""; position:absolute; right:-120px; top:-120px; width:420px; height:420px; border-radius:50%; background:radial-gradient(circle,rgba(198,153,43,.35),transparent 70%);}
.hero .wrap{position:relative; max-width:680px;}
.hero h1{font-size:clamp(2.6rem,9vw,3.2rem); margin-bottom:26px;}
.hero-lead{font-family:'Fraunces',serif; font-style:italic; font-size:1.15rem; color:var(--gold-light); line-height:1.65; margin-bottom:34px; max-width:560px;}
.hero-lead span{display:block; margin-bottom:6px;}

section{padding:64px 0;}
.section-cream{background:var(--cream);}
.section-dark{background:var(--ink); color:var(--paper);}
h2{font-size:clamp(1.35rem,3vw,1.75rem); margin-bottom:34px;}
.section-dark h2{color:var(--gold-light);}

.problem-item{padding:20px 0; border-top:1px solid var(--line);}
.problem-item:last-child{border-bottom:1px solid var(--line);}
.problem-item p{font-size:1.02rem; max-width:640px;}
.problem-item strong{font-weight:600;}

.lede{font-size:1.08rem; max-width:600px; margin-bottom:22px;}
.check-list{list-style:none;}
.check-list li{padding:9px 0 9px 26px; position:relative; max-width:600px;}
.check-list li::before{content:"—"; position:absolute; left:0; color:var(--gold);}
.section-dark .check-list li::before{color:var(--gold-light);}

.benefit-item{padding:18px 0; border-top:1px solid var(--line);}
.benefit-item:last-child{border-bottom:1px solid var(--line);}
.benefit-item p{max-width:620px;}
.note{margin-top:26px; font-size:.92rem; color:var(--ink-soft); max-width:600px;}

.steps{counter-reset:step; list-style:none;}
.steps li{display:flex; gap:18px; padding:22px 0; border-top:1px solid var(--line);}
.steps li:last-child{border-bottom:1px solid var(--line);}
.steps li::before{counter-increment:step; content:counter(step); font-family:'Fraunces',serif; font-size:1.3rem; color:var(--gold); flex:0 0 32px;}
.step-body h3{font-size:1.02rem; font-weight:600; margin-bottom:4px; font-family:'Inter',sans-serif;}
.step-body p{font-size:.95rem; color:var(--ink-soft);}

h3.license-title{font-family:'Fraunces',serif; font-weight:500; font-size:1.1rem; margin:26px 0 10px; color:var(--gold-light);}
.license-note{font-size:.88rem; color:rgba(244,239,227,.7); max-width:600px; margin-bottom:14px;}
.license-list{list-style:none; margin-bottom:6px;}
.license-list li{display:flex; justify-content:space-between; gap:16px; padding:10px 0; border-top:1px solid var(--line-dark); font-size:.92rem;}
.license-list li:last-child{border-bottom:1px solid var(--line-dark);}
.license-list li span:last-child{color:var(--gold-light); white-space:nowrap; font-size:.85rem;}

.faq-item{padding:20px 0; border-top:1px solid var(--line);}
.faq-item:last-child{border-bottom:1px solid var(--line);}
.faq-item h3{font-family:'Fraunces',serif; font-weight:500; font-size:1.08rem; margin-bottom:8px;}
.faq-item p{max-width:620px; color:var(--ink-soft);}

.cta-final{background:linear-gradient(160deg,#2a2113,var(--ink)); color:var(--paper); text-align:center; padding:76px 0;}
.cta-final h2{color:var(--gold-light); max-width:600px; margin:0 auto 30px;}
.disclaimer{margin-top:28px; font-size:.78rem; color:rgba(244,239,227,.6); max-width:560px; margin-left:auto; margin-right:auto; line-height:1.6;}

footer{background:var(--ink); color:rgba(244,239,227,.55); text-align:center; padding:28px 0; font-size:.78rem;}

@media(max-width:560px){
  section{padding:48px 0;}
  .hero{padding:60px 0 56px;}
}
</style>
</head>
<body>

<div class="promo">Alpha Gold — Đối tác đồng hành chính thức của DBG Markets</div>

<header class="nav">
  <div class="wrap">
    <span class="logo">ALPHA GOLD</span>
    <a class="btn-ghost" href="https://zalo.me/84986357807" target="_blank" rel="noopener">Nhắn Zalo ngay</a>
  </div>
</header>

<section class="hero">
  <div class="wrap">
    <h1>Ngừng giao dịch một mình.<br>Có chuyên gia kèm 1-1.<br>Hoàn toàn miễn phí.</h1>
    <p class="hero-lead">
      <span>Có những người, ngay lúc này, đã ngừng giao dịch một mình.</span>
      <span>Họ không giỏi hơn bạn — họ chỉ không còn chờ "khi nào sẵn sàng" nữa.</span>
      <span>Còn bạn — vẫn đang đợi thời điểm hoàn hảo, hay đã sẵn sàng bắt đầu?</span>
      <span>Thị trường không chờ ai, và khoảng cách giữa người có phương pháp với người chưa có, mỗi ngày lại rộng thêm một chút.</span>
    </p>
    <div class="btn-row">
      <a class="btn btn-primary" href="https://zalo.me/84986357807" target="_blank" rel="noopener">Nhắn Zalo ngay</a>
      <a class="btn btn-ghost" href="tel:0986357807">Gọi ngay: 0986.357.807</a>
    </div>
  </div>
</section>

<section class="section-cream">
  <div class="wrap">
    <h2>Bạn Có Đang Gặp Phải Những Điều Này?</h2>

    <div class="problem-item"><p><strong>Bạn đã âm thầm nhìn tài khoản giao dịch vàng của mình "bốc hơi" bao nhiêu lần rồi?</strong> Mỗi lần cắt lỗ/cháy là một lần tự hỏi: mình sai ở đâu, hay chỉ đang lặp lại vòng lặp cũ mà không thoát ra được.</p></div>

    <div class="problem-item"><p><strong>Khi mọi thứ đều đang tăng giá, bạn đã có thêm nguồn thu nhập nào cho mình chưa?</strong> Hay tiền lương, tiền tiết kiệm vẫn đứng yên một chỗ, trong khi giá cả mỗi ngày một leo thang.</p></div>

    <div class="problem-item"><p><strong>Vàng trong tay bạn tăng giá mỗi ngày trên bản tin — nhưng bạn có thực sự kiếm được từ nó không?</strong> Hay chỉ đang giữ một khối tài sản "nằm im", muốn xoay vòng sinh lời cũng không biết bắt đầu từ đâu.</p></div>

    <div class="problem-item"><p><strong>Tiền của bạn đang bị "chôn" trong cổ phiếu, trong crypto downtrend bao lâu rồi?</strong> Bạn còn định chờ đến khi nào để tiền của mình được làm việc trở lại?</p></div>

    <div class="problem-item"><p><strong>Bạn muốn tìm hiểu giao dịch vàng chỉ số, nhưng mỗi lần định bắt đầu lại khựng lại?</strong> "Lỡ đây cũng là một cái bẫy thì sao? Lỡ mình lại mất tiền vì tin nhầm người thì sao?"</p></div>

    <div class="problem-item"><p><strong>Là mẹ, bạn muốn con có những điều tốt nhất — nhưng bạn có đang phải cân đo từng khoản chi vì không có thu nhập của riêng mình?</strong> Bạn xứng đáng có một nguồn tài chính chủ động, để tự tin quyết định cho bản thân và cho con.</p></div>

    <div class="problem-item"><p><strong>Bạn từng đặt niềm tin vào một IB khác — rồi nhận lại điều gì?</strong> Rebate trễ hẹn, tin nhắn hỏi han không ai trả lời, và cảm giác bị bỏ rơi ngay khi cần hỗ trợ nhất.</p></div>
  </div>
</section>

<section class="section-dark">
  <div class="wrap">
    <h2>Alpha Gold là ai</h2>
    <p class="lede">Alpha Gold là đội ngũ chuyên phân tích xu hướng và đồng hành giao dịch vàng chỉ số (CFD), hợp tác cùng đối tác broker quốc tế DBG Markets. Chúng tôi không đưa cho bạn "lệnh để làm theo mù quáng" — mà đồng hành để bạn thực sự làm chủ giao dịch của mình.</p>
    <ul class="check-list">
      <li>Hiểu vì sao vào lệnh, không chỉ vào lệnh</li>
      <li>Xây dựng kỷ luật giao dịch — yếu tố quyết định kết quả dài hạn</li>
      <li>Có phương pháp phân tích rõ ràng, lặp lại được</li>
      <li>Luôn có người đồng hành xuyên suốt, không đơn độc</li>
    </ul>
  </div>
</section>

<section class="section-cream">
  <div class="wrap">
    <h2>Lợi ích khi đồng hành cùng Alpha Gold — miễn phí 100%</h2>
    <div class="benefit-item"><p>Kèm 1-1 xuyên suốt quá trình đầu tư — không phải nhóm chat trăm người bị bỏ quên</p></div>
    <div class="benefit-item"><p>Zoom thực chiến cùng Master — xem cách phân tích và ra quyết định thật</p></div>
    <div class="benefit-item"><p>Khóa đào tạo kiến thức phân tích thị trường miễn phí, cho cả người mới lẫn người có kinh nghiệm</p></div>
    <div class="benefit-item"><p>Tặng chỉ báo (indicator) hỗ trợ giao dịch miễn phí</p></div>
    <div class="benefit-item"><p>Cộng đồng nhà đầu tư và sự kiện thường xuyên — kết nối, học hỏi, không đơn độc</p></div>
    <div class="benefit-item"><p>Đồng hành về tâm lý giao dịch — vì tâm lý vững còn quan trọng hơn cả kỹ thuật</p></div>
    <p class="note">Vì sao miễn phí? Alpha Gold nhận hoa hồng từ đối tác DBG Markets dựa trên hoạt động giao dịch — chúng tôi không thu bất kỳ khoản phí nào từ bạn.</p>
  </div>
</section>

<section class="section-dark">
  <div class="wrap">
    <h2>Vì sao chọn DBG Markets</h2>

    <h3 class="license-title">Giấy phép hoạt động</h3>
    <p class="license-note">DBG Markets công bố sở hữu giấy phép từ ba cơ quan quản lý tài chính:</p>
    <ul class="license-list">
      <li><span>ASIC — Ủy ban Chứng khoán và Đầu tư Úc</span><span>Úc · 247017</span></li>
      <li><span>FCA — Cơ quan Quản lý Tài chính</span><span>Anh · 469459</span></li>
      <li><span>FSCA — Cơ quan Quản lý Hành vi Tài chính</span><span>Nam Phi · 41920</span></li>
    </ul>
    <p class="license-note">Ngoài ra, sàn còn được cho là có giấy phép từ VFSC (Vanuatu).</p>

    <ul class="check-list">
      <li>Hệ thống giao dịch nhanh, mượt, độ trễ thấp</li>
      <li>Thanh khoản tốt — nạp và rút nhanh chóng</li>
      <li>Đội ngũ hỗ trợ khách hàng 24/7, phản hồi nhanh</li>
      <li>Thường xuyên tổ chức sự kiện kết nối khách hàng và đối tác</li>
    </ul>
  </div>
</section>

<section class="section-cream">
  <div class="wrap">
    <h2>Quy trình tham gia</h2>
    <ol class="steps">
      <li><div class="step-body"><h3>Để lại thông tin</h3><p>Đăng ký hoặc nhắn tin trực tiếp cho Alpha Gold</p></div></li>
      <li><div class="step-body"><h3>Tư vấn 1-1 miễn phí</h3><p>Xác định mục tiêu và mức độ chấp nhận rủi ro của bạn</p></div></li>
      <li><div class="step-body"><h3>Mở tài khoản giao dịch</h3><p>Qua đường link đối tác Alpha Gold – DBG Markets</p></div></li>
      <li><div class="step-body"><h3>Bắt đầu hành trình được kèm cặp</h3><p>Học, thực chiến, giao dịch có kỷ luật cùng đội ngũ</p></div></li>
    </ol>
  </div>
</section>

<section class="section-cream">
  <div class="wrap">
    <h2>Câu hỏi thường gặp</h2>
    <div class="faq-item"><h3>Tham gia Alpha Gold có mất phí không?</h3><p>Hoàn toàn không. Mọi hoạt động đào tạo, kèm cặp, tư vấn đều miễn phí.</p></div>
    <div class="faq-item"><h3>Tôi hoàn toàn chưa biết gì về giao dịch, có tham gia được không?</h3><p>Được. Bạn sẽ được hướng dẫn từ nền tảng cơ bản nhất, theo tốc độ phù hợp với bạn.</p></div>
    <div class="faq-item"><h3>Alpha Gold có cam kết lợi nhuận không?</h3><p>Không một tổ chức uy tín nào có thể cam kết lợi nhuận trong đầu tư tài chính. Alpha Gold cam kết đồng hành, trang bị phương pháp và kỷ luật để bạn giao dịch hiệu quả và an toàn hơn.</p></div>
    <div class="faq-item"><h3>Tôi đang giao dịch qua IB khác, chuyển sang có được hỗ trợ tốt hơn không?</h3><p>Alpha Gold cam kết chăm sóc sát sao, rebate minh bạch đúng hạn, hỗ trợ nạp và rút nhanh chóng 24/7.</p></div>
  </div>
</section>

<section class="cta-final" id="dang-ky">
  <div class="wrap">
    <h2>Đừng để thêm một ngày nữa trôi qua trong thua lỗ và mất phương hướng</h2>
    <div class="btn-row btn-row-center">
      <a class="btn btn-primary" href="https://zalo.me/84986357807" target="_blank" rel="noopener">Nhắn Zalo ngay</a>
      <a class="btn btn-ghost" href="tel:0986357807">Gọi ngay: 0986.357.807</a>
    </div>
    <p class="contact-email">Hoặc email cho chúng tôi: <a href="mailto:alphagold8386@gmail.com">alphagold8386@gmail.com</a></p>
    <p class="disclaimer">Giao dịch vàng chỉ số (CFD) tiềm ẩn rủi ro cao và có thể dẫn đến thua lỗ vượt quá vốn đầu tư ban đầu. Nội dung trên trang mang tính chất giáo dục, không phải lời khuyên đầu tư. Vui lòng cân nhắc kỹ khả năng tài chính và mức độ chấp nhận rủi ro trước khi tham gia.</p>
  </div>
</section>

<footer>© Alpha Gold — Đối tác đồng hành của DBG Markets<br>Zalo/Điện thoại: <a href="tel:0986357807">0986.357.807</a> · Email: <a href="mailto:alphagold8386@gmail.com">alphagold8386@gmail.com</a></footer>

</body>
</html>
