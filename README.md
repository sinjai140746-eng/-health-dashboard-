```html
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Personal Health Dashboard (7-Day Summary)</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #f8fafc;
      --card: #ffffff;
      --text-main: #0f172a;
      --text-muted: #64748b;
      --border: #e2e8f0;
      --accent-exercise: #10b981;
      --accent-sleep: #6366f1;
      --accent-water: #0ea5e9;
      --accent-warn: #f59e0b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Prompt', sans-serif;
      background-color: var(--bg);
      color: var(--text-main);
      line-height: 1.5;
      padding: 24px 16px;
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
    }

    /* Header */
    .header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 24px;
      gap: 12px;
    }

    .header h1 {
      font-size: 1.6rem;
      font-weight: 600;
      color: var(--text-main);
    }

    .header p {
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    .user-badge {
      background: var(--card);
      border: 1px solid var(--border);
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 500;
      color: var(--text-main);
      box-shadow: 0 1px 2px rgba(0,0,0,0.03);
    }

    .user-badge span {
      color: var(--accent-exercise);
      font-weight: 600;
    }

    /* Notice Banner for Placeholder Data */
    .notice {
      background: #fffbeb;
      border: 1px solid #fde68a;
      color: #92400e;
      padding: 10px 16px;
      border-radius: 10px;
      font-size: 0.85rem;
      margin-bottom: 20px;
    }

    /* KPI Grid */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 16px;
      margin-bottom: 24px;
    }

    .kpi-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.04);
      position: relative;
      overflow: hidden;
    }

    .kpi-card::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      width: 4px;
      height: 100%;
    }

    .kpi-card.ex::before { background: var(--accent-exercise); }
    .kpi-card.time::before { background: #14b8a6; }
    .kpi-card.sleep::before { background: var(--accent-sleep); }
    .kpi-card.water::before { background: var(--accent-water); }

    .kpi-title {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .kpi-value {
      font-size: 1.75rem;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .kpi-sub {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    /* Main Content Grid */
    .content-grid {
      display: grid;
      grid-template-columns: 1.3fr 1fr;
      gap: 20px;
    }

    @media (max-width: 860px) {
      .content-grid {
        grid-template-columns: 1fr;
      }
    }

    .panel {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.04);
    }

    .panel h2 {
      font-size: 1.1rem;
      font-weight: 600;
      margin-bottom: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .chart-wrapper {
      position: relative;
      height: 300px;
      width: 100%;
    }

    /* Table */
    .table-responsive {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
    }

    th {
      text-align: left;
      padding: 10px 8px;
      color: var(--text-muted);
      font-weight: 500;
      border-bottom: 1px solid var(--border);
      font-size: 0.8rem;
    }

    td {
      padding: 12px 8px;
      border-bottom: 1px solid #f1f5f9;
    }

    tr:last-child td {
      border-bottom: none;
    }

    .badge {
      display: inline-block;
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 500;
    }

    .badge-active {
      background: #d1fae5;
      color: #065f46;
    }

    .badge-rest {
      background: #f1f5f9;
      color: #475569;
    }

    .low-water {
      color: #dc2626;
      font-weight: 500;
    }
  </style>
</head>
<body>

  <div class="container">
    <!-- Header -->
    <div class="header">
      <div>
        <h1>แดชบอร์ดสุขภาพส่วนตัว (7 วันล่าสุด)</h1>
        <p>สรุปพฤติกรรมการออกกำลังกาย การนอนหลับ และการดื่มน้ำ</p>
      </div>
      <div class="user-badge">
        น้ำหนักตัว: <span>85 กก.</span> &nbsp;|&nbsp; เป้าหมาย: <span>5 วัน/สัปดาห์</span>
      </div>
    </div>

    <div class="notice">
      💡 <strong>หมายเหตุ:</strong> ข้อมูลวันที่ 9–13 ก.ย. เป็นข้อมูลตัวอย่างจำลอง สามารถแก้ไขตัวเลขในตัวแปร <code>healthData</code> ภายในโค้ด JavaScript ด้านล่างเพื่อให้ตรงกับข้อมูลจริงของคุณได้ทันที
    </div>

    <!-- KPI Cards -->
    <div class="kpi-grid">
      <div class="kpi-card ex">
        <div class="kpi-title">จำนวนวันออกกำลังกาย</div>
        <div class="kpi-value" id="kpi-days">-</div>
        <div class="kpi-sub">เป้าหมาย: 5 วัน/สัปดาห์</div>
      </div>

      <div class="kpi-card time">
        <div class="kpi-title">เวลาออกกำลังกายรวม</div>
        <div class="kpi-value" id="kpi-minutes">-</div>
        <div class="kpi-sub">เกณฑ์มาตรฐาน: ≥ 150 นาที/สัปดาห์</div>
      </div>

      <div class="kpi-card sleep">
        <div class="kpi-title">ชั่วโมงนอนเฉลี่ย</div>
        <div class="kpi-value" id="kpi-sleep">-</div>
        <div class="kpi-sub">เกณฑ์มาตรฐาน: 7.0 – 9.0 ชม./คืน</div>
      </div>

      <div class="kpi-card water">
        <div class="kpi-title">ปริมาณน้ำดื่มเฉลี่ย</div>
        <div class="kpi-value" id="kpi-water">-</div>
        <div class="kpi-sub">เกณฑ์แนะนำ (85 กก.): ~2.6 – 2.8 ลิตร/วัน</div>
      </div>
    </div>

    <!-- Chart & Daily Logs -->
    <div class="content-grid">
      <!-- Trend Chart -->
      <div class="panel">
        <h2>แนวโน้มการนอนหลับ & ปริมาณน้ำดื่ม</h2>
        <div class="chart-wrapper">
          <canvas id="healthChart"></canvas>
        </div>
      </div>

      <!-- Activity List -->
      <div class="panel">
        <h2>รายการกิจกรรมรายวัน</h2>
        <div class="table-responsive">
          <table>
            <thead>
              <tr>
                <th>วันที่</th>
                <th>กิจกรรม</th>
                <th>นอน</th>
                <th>น้ำ</th>
              </tr>
            </thead>
            <tbody id="activity-table-body">
              <!-- Populated by JS -->
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>

  <script>
    // ==========================================
    // 1. แก้ไขข้อมูล 7 วันของคุณตรงนี้ได้เลย
    // ==========================================
    const healthData = [
      { date: "7 ก.ย. (จ.)", activity: "วิ่ง", minutes: 30, sleep: 7.2, water: 1.8 },
      { date: "8 ก.ย. (อ.)", activity: "ปั่นจักรยาน", minutes: 45, sleep: 6.5, water: 1.5 },
      { date: "9 ก.ย. (พ.)", activity: "พักผ่อน", minutes: 0, sleep: 7.5, water: 2.2 },
      { date: "10 ก.ย. (พฤ.)", activity: "เวทเทรนนิ่ง", minutes: 40, sleep: 6.8, water: 2.5 },
      { date: "11 ก.ย. (ศ.)", activity: "วิ่ง", minutes: 35, sleep: 7.0, water: 2.4 },
      { date: "12 ก.ย. (ส.)", activity: "เดินเร็ว", minutes: 40, sleep: 8.0, water: 2.6 },
      { date: "13 ก.ย. (อา.)", activity: "พักผ่อน", minutes: 0, sleep: 7.8, water: 2.1 }
    ];

    // ==========================================
    // 2. คำนวณค่า KPI อัตโนมัติ
    // ==========================================
    const activeDays = healthData.filter(d => d.minutes > 0).length;
    const totalMinutes = healthData.reduce((sum, d) => sum + d.minutes, 0);
    const avgSleep = (healthData.reduce((sum, d) => sum + d.sleep, 0) / healthData.length).toFixed(1);
    const avgWater = (healthData.reduce((sum, d) => sum + d.water, 0) / healthData.length).toFixed(2);

    document.getElementById("kpi-days").textContent = `${activeDays} / 7 วัน`;
    document.getElementById("kpi-minutes").textContent = `${totalMinutes} นาที`;
    document.getElementById("kpi-sleep").textContent = `${avgSleep} ชม.`;
    document.getElementById("kpi-water").textContent = `${avgWater} ลิตร`;

    // ==========================================
    // 3. แสดงรายการกิจกรรมรายวันในตาราง
    // ==========================================
    const tbody = document.getElementById("activity-table-body");
    healthData.forEach(item => {
      const tr = document.createElement("tr");
      const activityBadge = item.minutes > 0
        ? `<span class="badge badge-active">${item.activity} (${item.minutes} น.)</span>`
        : `<span class="badge badge-rest">${item.activity}</span>`;

      const waterClass = item.water < 2.0 ? 'class="low-water"' : '';

      tr.innerHTML = `
        <td><strong>${item.date}</strong></td>
        <td>${activityBadge}</td>
        <td>${item.sleep} ชม.</td>
        <td ${waterClass}>${item.water} ลิตร</td>
      `;
      tbody.appendChild(tr);
    });

    // ==========================================
    // 4. สร้างกราฟแนวโน้มด้วย Chart.js
    // ==========================================
    const ctx = document.getElementById("healthChart").getContext("2d");
    new Chart(ctx, {
      type: "line",
      data: {
        labels: healthData.map(d => d.date),
        datasets: [
          {
            label: "ชั่วโมงนอน (ชม.)",
            data: healthData.map(d => d.sleep),
            borderColor: "#6366f1",
            backgroundColor: "rgba(99, 102, 241, 0.12)",
            borderWidth: 2.5,
            tension: 0.35,
            fill: true,
            yAxisID: "ySleep",
            pointRadius: 4
          },
          {
            label: "ปริมาณน้ำ (ลิตร)",
            data: healthData.map(d => d.water),
            borderColor: "#0ea5e9",
            backgroundColor: "#0ea5e9",
            borderWidth: 2.5,
            borderDash: [5, 4],
            tension: 0.35,
            fill: false,
            yAxisID: "yWater",
            pointRadius: 4
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: {
          mode: "index",
          intersect: false
        },
        plugins: {
          legend: {
            position: "top",
            labels: {
              font: { family: "Prompt", size: 12 },
              usePointStyle: true
            }
          }
        },
        scales: {
          x: {
            grid: { display: false },
            ticks: { font: { family: "Prompt", size: 11 } }
          },
          ySleep: {
            type: "linear",
            position: "left",
            min: 4,
            max: 10,
            title: {
              display: true,
              text: "ชั่วโมงนอน (ชม.)",
              color: "#6366f1",
              font: { family: "Prompt", size: 11 }
            },
            ticks: { font: { family: "Prompt", size: 11 } }
          },
          yWater: {
            type: "linear",
            position: "right",
            min: 0,
            max: 4,
            grid: { drawOnChartArea: false },
            title: {
              display: true,
              text: "ปริมาณน้ำ (ลิตร)",
              color: "#0ea5e9",
              font: { family: "Prompt", size: 11 }
            },
            ticks: { font: { family: "Prompt", size: 11 } }
          }
        }
      }
    });
  </script>
</body>
</html>

```
