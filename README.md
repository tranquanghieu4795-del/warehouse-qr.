warehouse-qr/
├─ app.js
├─ package.json
├─ db/
│  └─ schema.sql
├─ public/
│  └─ index.html
└─ README.md
{
  "name": "warehouse-qr",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "pg": "^8.11.1",
    "cors": "^2.8.5",
    "body-parser": "^1.20.2"
  }
}
CREATE TABLE IF NOT EXISTS products (
  id SERIAL PRIMARY KEY,
  sku VARCHAR(64) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  unit VARCHAR(32) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS batches (
  id SERIAL PRIMARY KEY,
  product_id INT REFERENCES products(id),
  batch_code VARCHAR(128) NOT NULL,
  location VARCHAR(128),
  mfg_date DATE,
  exp_date DATE,
  qty INT NOT NULL DEFAULT 0,
  qr_payload TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS inventory_events (
  id SERIAL PRIMARY KEY,
  batch_id INT REFERENCES batches(id),
  event_type VARCHAR(16) NOT NULL,
  qty INT NOT NULL,
  from_location VARCHAR(128),
  to_location VARCHAR(128),
  note TEXT,
  created_by VARCHAR(128),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS scan_logs (
  id SERIAL PRIMARY KEY,
  batch_id INT REFERENCES batches(id),
  scanner VARCHAR(128),
  source VARCHAR(64),
  user_agent TEXT,
  ip VARCHAR(64),
  created_at TIMESTAMP DEFAULT NOW()
);
import express from 'express';
import bodyParser from 'body-parser';
import cors from 'cors';
import pg from 'pg';
import fs from 'fs';

const { Pool } = pg;

// Đọc biến môi trường (Railway sẽ cấp DATABASE_URL/PORT)
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: process.env.DATABASE_SSL === 'true' ? { rejectUnauthorized: false } : undefined
});

const app = express();
app.use(cors());
app.use(bodyParser.json());
app.use(express.static('public'));

// Khởi tạo DB (chạy schema.sql lần đầu)
async function initDb() {
  const sql = fs.readFileSync('./db/schema.sql', 'utf8');
  await pool.query(sql);
  console.log('Database initialized');
}
initDb().catch(console.error);

// API sản phẩm
app.post('/api/products', async (req, res) => {
  const { sku, name, unit } = req.body;
  try {
    const { rows } = await pool.query(
      'INSERT INTO products(sku, name, unit) VALUES($1,$2,$3) RETURNING *',
      [sku, name, unit]
    );
    res.status(201).json(rows[0]);
  } catch (e) {
    res.status(400).json({ error: e.message });
  }
});

// API tạo lô + payload QR
app.post('/api/batches', async (req, res) => {
  const { product_id, batch_code, location, mfg_date, exp_date, qty } = req.body;
  try {
    // Dùng URL GET để thuận tiện quét bằng máy quét/điện thoại
    const publicBase = process.env.PUBLIC_BASE_URL || 'http://localhost:' + (process.env.PORT || 3000);
    const qrUrl = `${publicBase}/scan?batch=${batch_code}`;

    const { rows } = await pool.query(
      `INSERT INTO batches(product_id, batch_code, location, mfg_date, exp_date, qty, qr_payload)
       VALUES($1,$2,$3,$4,$5,$6,$7) RETURNING *`,
      [product_id, batch_code, location, mfg_date || null, exp_date || null, qty || 0, qrUrl]
    );
    res.status(201).json(rows[0]);
  } catch (e) {
    res.status(400).json({ error: e.message });
  }
});

// Ghi nhận quét QR qua GET (máy quét/điện thoại mở URL)
app.get('/scan', async (req, res) => {
  const batch_code = req.query.batch;
  try {
    const { rows } = await pool.query('SELECT id FROM batches WHERE batch_code=$1', [batch_code]);
    if (!rows.length) return res.status(404).send('Batch not found');

    const batch_id = rows[0].id;
    await pool.query(
      `INSERT INTO scan_logs(batch_id, scanner, source, user_agent, ip)
       VALUES($1,$2,$3,$4,$5)`,
      [batch_id, 'anonymous', 'GET', req.headers['user-agent'], req.ip]
    );

    res.send(`Đã ghi nhận quét cho lô ${batch_code}`);
  } catch (e) {
    res.status(400).send(e.message);
  }
});

// Nhập kho
app.post('/api/inventory/in', async (req, res) => {
  const { batch_id, qty, note, created_by } = req.body;
  try {
    await pool.query('BEGIN');
    await pool.query(
      `INSERT INTO inventory_events(batch_id, event_type, qty, note, created_by)
       VALUES($1,'IN',$2,$3,$4)`,
      [batch_id, qty, note, created_by]
    );
    await pool.query(`UPDATE batches SET qty = qty + $1 WHERE id = $2`, [qty, batch_id]);
    await pool.query('COMMIT');
    res.json({ ok: true });
  } catch (e) {
    await pool.query('ROLLBACK');
    res.status(400).json({ error: e.message });
  }
});

// Xuất kho
app.post('/api/inventory/out', async (req, res) => {
  const { batch_id, qty, note, created_by } = req.body;
  try {
    await pool.query('BEGIN');
    const { rows } = await pool.query(`SELECT qty FROM batches WHERE id=$1`, [batch_id]);
    if (!rows.length) throw new Error('Batch not found');
    if (rows[0].qty < qty) throw new Error('Tồn kho không đủ');

    await pool.query(
      `INSERT INTO inventory_events(batch_id, event_type, qty, note, created_by)
       VALUES($1,'OUT',$2,$3,$4)`,
      [batch_id, qty, note, created_by]
    );
    await pool.query(`UPDATE batches SET qty = qty - $1 WHERE id = $2`, [qty, batch_id]);
    await pool.query('COMMIT');
    res.json({ ok: true });
  } catch (e) {
    await pool.query('ROLLBACK');
    res.status(400).json({ error: e.message });
  }
});

// Thống kê
app.get('/api/stats/overview', async (_req, res) => {
  const q = `
    SELECT
      (SELECT COUNT(*) FROM products) AS products,
      (SELECT COUNT(*) FROM batches) AS batches,
      (SELECT COALESCE(SUM(qty),0) FROM batches) AS total_qty,
      (SELECT COUNT(*) FROM scan_logs WHERE created_at > NOW() - INTERVAL '30 days') AS scans_30d
  `;
  const { rows } = await pool.query(q);
  res.json(rows[0]);
});

// Serve trang chủ
app.get('/', (_req, res) => {
  res.sendFile(process.cwd() + '/public/index.html');
});

app.listen(process.env.PORT || 3000, () => {
  console.log('Server running on port', process.env.PORT || 3000);
});
  <!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Kho - Tạo & Quét QR</title>
  <script src="https://cdn.jsdelivr.net/npm/qrcode@1.5.1/build/qrcode.min.js"></script>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 900px; margin: 24px auto; }
    .card { border: 1px solid #ddd; padding: 16px; margin-bottom: 16px; border-radius: 8px; }
    .row { display: flex; gap: 16px; }
    .col { flex: 1; }
    canvas { border: 1px dashed #aaa; }
    input, button { margin: 6px 0; padding: 8px; }
  </style>
</head>
<body>
  <h1>Hệ thống kho: Tạo & Quét QR</h1>

  <div class="card">
    <h2>Tạo mã QR cho lô</h2>
    <div class="row">
      <div class="col">
        <label>SKU</label>
        <input id="sku" placeholder="VD: SP-001" />
        <label>Tên sản phẩm</label>
        <input id="name" placeholder="VD: Sản phẩm A" />
        <label>Đơn vị</label>
        <input id="unit" placeholder="cai/thung/kg" />
        <label>Mã lô</label>
        <input id="batch" placeholder="VD: L2025-11" />
        <label>Vị trí</label>
        <input id="loc" placeholder="Kệ A1" />
        <label>Ngày SX</label>
        <input id="mfg" type="date" />
        <label>Hạn dùng</label>
        <input id="exp" type="date" />
        <label>Số lượng ban đầu</label>
        <input id="qty" type="number" value="0" />
        <button id="createBtn">Tạo lô + QR</button>
      </div>
      <div class="col">
        <canvas id="qrCanvas"></canvas>
        <div id="payload"></div>
      </div>
    </div>
  </div>

  <div class="card">
    <h2>Quét (ghi nhận) QR</h2>
    <label>Mã lô (batch_code)</label>
    <input id="scanBatchCode" />
    <label>Thiết bị/Người quét</label>
    <input id="scanner" placeholder="Thiết bị 1" />
    <button id="scanBtn">Ghi nhận quét</button>
    <div id="scanStatus"></div>
  </div>

  <div class="card">
    <h2>Thống kê tổng quan</h2>
    <button id="refreshStats">Lấy thống kê</button>
    <pre id="stats"></pre>
  </div>

<script>
  const API = '';

  async function post(url, body) {
    const res = await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(body)
    });
    return res.json();
  }

  document.getElementById('createBtn').onclick = async () => {
    const sku = document.getElementById('sku').value.trim();
    const name = document.getElementById('name').value.trim() || sku;
    const unit = document.getElementById('unit').value.trim() || 'cai';
    const batch_code = document.getElementById('batch').value.trim();
    const location = document.getElementById('loc').value.trim();
    const mfg_date = document.getElementById('mfg').value || null;
    const exp_date = document.getElementById('exp').value || null;
    const qty = parseInt(document.getElementById('qty').value || '0', 10);

    const product = await post('/api/products', { sku, name, unit });
    const batch = await post('/api/batches', {
      product_id: product.id, batch_code, location, mfg_date, exp_date, qty
    });

    const payloadText = batch.qr_payload;
    document.getElementById('payload').innerText = payloadText;

    QRCode.toCanvas(document.getElementById('qrCanvas'), payloadText, { width: 256 }, (err) => {
      if (err) alert('Lỗi tạo QR: ' + err.message);
    });
  };

  document.getElementById('scanBtn').onclick = async () => {
    const batch_code = document.getElementById('scanBatchCode').value.trim();
    const scanner = document.getElementById('scanner').value.trim() || 'unknown';

    // gọi endpoint GET /scan để ghi nhận
    const res = await fetch(`/scan?batch=${encodeURIComponent(batch_code)}`);
    const text = await res.text();
    document.getElementById('scanStatus').innerText = text;
  };

  document.getElementById('refreshStats').onclick = async () => {
    const res = await fetch(`/api/stats/overview`);
    const data = await res.json();
    document.getElementById('stats').innerText = JSON.stringify(data, null, 2);
  };
</script>
</body>
</html>
# Warehouse QR System

Ứng dụng Node.js + PostgreSQL để tạo mã QR cho kho, ghi nhận quét và thống kê.

## Deploy nhanh trên Railway

Bấm nút dưới đây để triển khai ngay:

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template?templateUrl=https://github.com/<your-username>/warehouse-qr)

## Hướng dẫn

1. Sau khi deploy, Railway sẽ tạo service Node.js và PostgreSQL.
2. Vào tab Variables, thêm:
   - `DATABASE_URL` = chuỗi kết nối Postgres (Railway cấp sẵn).
   - `PUBLIC_BASE_URL` = URL public của app (ví dụ: https://warehouse-qr.up.railway.app).
   - `DATABASE_SSL` = `true`.
3. Redeploy để QR payload dùng đúng domain.
4. Truy cập URL public để tạo sản phẩm, lô, sinh QR, quét và xem thống kê.

