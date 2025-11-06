<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Maruf on Topup BD</title>
  <style>
    :root{--accent:#0b74de}
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Noto Sans',sans-serif;margin:0;padding:0;background:#f6f8fb;color:#0b2239}
    .container{max-width:920px;margin:32px auto;padding:20px;background:white;border-radius:12px;box-shadow:0 6px 24px rgba(6,22,38,0.08)}
    header{display:flex;align-items:center;gap:14px}
    .logo{width:66px;height:66px;background:linear-gradient(135deg,var(--accent),#0b3f91);border-radius:10px;display:grid;place-items:center;color:#fff;font-weight:700}
    h1{margin:0;font-size:20px}
    p.lead{margin:6px 0 18px;color:#28425a}
    form{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    label{display:block;font-size:13px;margin-bottom:6px}
    input,select,button,textarea{width:100%;padding:10px;border:1px solid #d6e0ef;border-radius:8px;font-size:14px}
    textarea{min-height:80px}
    .full{grid-column:1/-1}
    .right-col{background:#fcfdff;padding:12px;border-radius:8px;border:1px solid #eef4ff}
    .pay-info{font-weight:600}
    .bkash{display:flex;align-items:center;gap:10px}
    .cod-box{background:#eef7ff;padding:12px;border-radius:8px;margin-top:12px}
    .btn{background:var(--accent);color:white;border:none;padding:10px 12px;border-radius:8px;cursor:pointer}
    .muted{color:#547089;font-size:13px}
    .success{background:#e9fbef;border:1px solid #b8efcf;padding:10px;border-radius:8px;margin-top:12px;color:#134b2b}
    footer{font-size:13px;color:#5b6d81;margin-top:18px}
    @media (max-width:680px){form{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">MT</div>
      <div>
        <h1>Maruf on Topup BD — Free Fire Topup</h1>
        <p class="lead">দ্রুত ও নিরাপদ Free Fire UC টপআপ — টাকা পাঠান নিচের bKash নম্বরে, তারপর অর্ডার কোড তৈরি করে দিন।</p>
      </div>
    </header>

    <main style="display:grid;grid-template-columns:2fr 1fr;gap:14px;margin-top:18px">
      <section>
        <form id="orderForm">
          <div>
            <label>Player ID (Free Fire)</label>
            <input type="text" id="playerId" placeholder="উদাহরণ: 123456789" required>
          </div>

          <div>
            <label>Server</label>
            <input type="text" id="server" placeholder="উদাহরণ: 1" required>
          </div>

          <div>
            <label>টপআপ পরিমাণ (TK)</label>
            <input type="number" id="amount" placeholder="Example: 100" required min="10">
          </div>

          <div>
            <label>পেমেন্ট মাধ্যম</label>
            <select id="method">
              <option value="bKash">bKash</option>
              <option value="Rocket">Rocket</option>
              <option value="Nagad">Nagad</option>
            </select>
          </div>

          <div class="full">
            <label>পেমেন্ট ট্রান্সএকশন আইডি (TXN) (পঠানো হয়ে থাকলে)</label>
            <input type="text" id="txn" placeholder="Optional: Trx ID/Reference">
          </div>

          <div class="full">
            <label>বিশেষ নোট (যদি থাকে)</label>
            <textarea id="note" placeholder="উদাহরণ: বিকাশ পেমেন্ট স্ক্রিনশট আছে"></textarea>
          </div>

          <div class="full">
            <button type="button" class="btn" id="createCod">Order তৈরি করে COD দেখান</button>
          </div>
        </form>

        <div id="resultArea"></div>
      </section>

      <aside class="right-col">
        <div>
          <p class="muted">পেমেন্ট পাঠাবেন নিচের নম্বরে:</p>
          <div style="display:flex;align-items:center;justify-content:space-between;margin-top:8px">
            <div>
              <div class="pay-info">bKash Personal</div>
              <div style="font-size:18px;font-weight:700;margin-top:6px">01300032934</div>
              <div class="muted">নাম: Maruf</div>
            </div>
          </div>

          <div style="margin-top:12px" class="muted">পেমেন্ট করার পর "Order তৈরি করে COD দেখান" বাটন টিপে তৈরি করা কোডটি কপি করে আমায় পাঠান।</div>
        </div>

        <div style="margin-top:14px">
          <strong>কীভাবে কাজ করে</strong>
          <ol style="padding-left:18px;margin-top:8px" class="muted">
            <li>আপনি টাকাটা উপরের নম্বরে পাঠান।</li>
            <li>TXN ID থাকলে ফর্মে লিখুন।</li>
            <li>"Order তৈরি করে COD দেখান" চাপুন — সিস্টেম একটি ইউনিক কোড বানাবে।</li>
            <li>কোড পাঠালে আমি যাচাই করে টপআপ করে দেবো।</li>
          </ol>
        </div>

        <div style="margin-top:12px" class="muted"><strong>নোট:</strong> লাইভ সার্ভিস চালু করতে হলে SSL এবং ব্যাকএন্ড লাগবে — এই ফাইলটা কেবল ফ্রন্ট‑এন্ড টেম্পলেট।</div>
      </aside>
    </main>

    <footer>
      <div>© Maruf on Topup BD • Prepared for you — edit করলে নিজের মোবাইল বা বিকাশ নম্বর বদলাতে পারেন।</div>
    </footer>
  </div>

  <script>
    function generateOrderCode(){
      // 6-digit alphanumeric code
      const chars = 'ABCDEFGHJKMNPQRSTUVWXYZ23456789';
      let s='';
      for(let i=0;i<6;i++) s += chars[Math.floor(Math.random()*chars.length)];
      // add timestamp short
      const ts = Date.now().toString().slice(-4);
      return (s+ts).slice(0,10);
    }

    document.getElementById('createCod').addEventListener('click',()=>{
      const player = document.getElementById('playerId').value.trim();
      const server = document.getElementById('server').value.trim();
      const amount = document.getElementById('amount').value.trim();
      const method = document.getElementById('method').value;
      const txn = document.getElementById('txn').value.trim();
      const note = document.getElementById('note').value.trim();

      if(!player || !server || !amount){
        alert('অনুগ্রহ করে Player ID, Server এবং Amount পূরণ করুন।');
        return;
      }

      const code = generateOrderCode();
      const now = new Date().toLocaleString('bn-BD');

      const summary = document.createElement('div');
      summary.className = 'cod-box';
      summary.innerHTML = `
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div>
            <div style="font-weight:700;font-size:18px">Order Code: <span id=oc>${code}</span></div>
            <div class="muted" style="margin-top:6px">আপনি এই কোডটি আমাদের পাঠাবেন পেমেন্ট যাচাইয়ের জন্য।</div>
          </div>
          <div style="display:flex;gap:8px">
            <button class="btn" id="copyBtn">কপি</button>
            <button class="btn" id="confirmBtn">পাঠানো হয়েছে</button>
          </div>
        </div>
        <hr style="margin:12px 0">
        <div class="muted"><strong>Order Summary</strong></div>
        <div style="margin-top:8px">Player ID: ${player}</div>
        <div>Server: ${server}</div>
        <div>Amount: ৳${amount}</div>
        <div>Payment method: ${method}</div>
        <div>TXN: ${txn || 'N/A'}</div>
        <div>Note: ${note || '—'}</div>
        <div class="muted" style="margin-top:8px">Created: ${now}</div>
      `;

      const resultArea = document.getElementById('resultArea');
      resultArea.innerHTML = '';
      resultArea.appendChild(summary);

      document.getElementById('copyBtn').addEventListener('click',()=>{
        navigator.clipboard.writeText(code).then(()=>{
          alert('Order code কপি করা হয়েছে: ' + code);
        }).catch(()=>{ alert('কপিতে অসুবিধা — ব্রাউজার অনুমতি চেক করুন'); });
      });

      document.getElementById('confirmBtn').addEventListener('click',()=>{
        const box = document.createElement('div');
        box.className='success';
        box.innerText = 'ধন্যবাদ — কোডটি পাঠানো হয়েছে। আমি দ্রুত যাচাই করে আপনাকে জানিয়ে দেবো (এই টেমপ্লেটে ব্যাকএন্ড যোগ করলে স্বয়ংক্রিয় করা যাবে)।';
        resultArea.appendChild(box);
      });
    });
  </script>
</body>
</html>
