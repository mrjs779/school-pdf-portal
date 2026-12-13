<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>परीक्षा परिणाम अंक तालिका - 2026-27</title>
  <style>
    body { font-family: Arial, sans-serif; background-color: #f0f4f8; text-align: center; padding: 15px; }
    .box { background: white; max-width: 520px; margin: auto; padding: 20px; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.12); }
    .school-header h2 { margin: 0 0 5px 0; color: #003d82; font-size: 20px; }
    .school-header p { margin: 3px 0; font-weight: bold; color: #444; font-size: 14px; }
    input { width: 75%; padding: 10px; margin: 12px 0; border: 1px solid #ccc; border-radius: 5px; font-size: 16px; text-align: center; }
    button { background: #0056b3; color: white; border: none; padding: 10px 22px; border-radius: 5px; font-size: 16px; cursor: pointer; }
    button:hover { background: #003d82; }
    table { width: 100%; border-collapse: collapse; margin-top: 15px; font-size: 14px; }
    th, td { border: 1px solid #999; padding: 8px; text-align: left; }
    th { background-color: #0056b3; color: white; }
    .info-table th { background-color: #e9f0f7; color: #222; width: 42%; }
    .sub-table th { text-align: center; }
    .sub-table td:last-child { text-align: center; font-weight: bold; }
    .disclaimer { margin-top: 15px; font-size: 12px; color: #b30000; background: #fff3f3; padding: 8px; border: 1px dashed #b30000; border-radius: 5px; }
    .print-btn { background: #28a745; margin-top: 15px; }
    @media print {
      .no-print { display: none; }
      body { background: white; padding: 0; }
      .box { box-shadow: none; border: 1px solid #000; max-width: 100%; }
    }
  </style>
</head>
<body>

<div class="box">
  <div class="school-header">
    <h2>सरस्वती शिशु मंदिर महुडिया बडोद आगर मालवा (मध्यप्रदेश)</h2>
    <p>परीक्षा परिणाम अंक तालिका (Exam Result Mark Sheet)</p>
    <p>सत्र 2026-27</p>
  </div>

  <div class="no-print">
    <input type="text" id="rollInput" placeholder="रोल नंबर दर्ज करें (जैसे: 77701)">
    <br>
    <button onclick="checkResult()">परिणाम देखें</button>
  </div>

  <div id="resultArea"></div>
</div>

<script>
  // यहाँ छात्रों का डेटा है - विषयों के सामने "-" हटाकर नंबर लिखें
  const studentData = {
    "77701": {
      enrollment: "602",
      name: "Vidya Kumari",
      father: "Meherban Lal",
      medium: "हिन्दी",
      hindi: "-", 
      english: "-",
      sanskrit: "-",
      math: "-",
      science: "-",
      social: "-",
      total: "-",
      result: "-",
      category: "-"
    },
    "77702": {
      enrollment: "616",
      name: "Rameshwar Lal",
      father: "Prakash Lal",
      medium: "हिन्दी",
      hindi: "-",
      english: "-",
      sanskrit: "-",
      math: "-",
      science: "-",
      social: "-",
      total: "-",
      result: "-",
      category: "-"
    },
    "77703": {
      enrollment: "599",
      name: "Gayatri Kunwar",
      father: "Rajendra Singh",
      medium: "हिन्दी",
      hindi: "-",
      english: "-",
      sanskrit: "-",
      math: "-",
      science: "-",
      social: "-",
      total: "-",
      result: "-",
      category: "-"
    },
    "77704": {
      enrollment: "620",
      name: "Durga Kunwar",
      father: "Madan Singh",
      medium: "हिन्दी",
      hindi: "-",
      english: "-",
      sanskrit: "-",
      math: "-",
      science: "-",
      social: "-",
      total: "-",
      result: "-",
      category: "-"
    },
    "77705": {
      enrollment: "622",
      name: "Kusum Kunwar",
      father: "Bane Singh",
      medium: "हिन्दी",
      hindi: "-",
      english: "-",
      sanskrit: "-",
      math: "-",
      science: "-",
      social: "-",
      total: "-",
      result: "-",
      category: "-"
    }
  };

  function checkResult() {
    const roll = document.getElementById("rollInput").value.trim();
    const area = document.getElementById("resultArea");
    const s = studentData[roll];

    if (s) {
      area.innerHTML = `
        <table class="info-table">
          <tr><th>Roll Number / रोल नम्बर</th><td><b>${roll}</b></td></tr>
          <tr><th>Enrollment No.</th><td>${s.enrollment}</td></tr>
          <tr><th>Student Name</th><td>${s.name}</td></tr>
          <tr><th>Father's Name</th><td>${s.father}</td></tr>
          <tr><th>माध्यम (Medium)</th><td>${s.medium}</td></tr>
        </table>

        <table class="sub-table">
          <tr><th>Subject / विषय</th><th>प्राप्तांक / Marks</th></tr>
          <tr><td>Hindi (हिन्दी)</td><td>${s.hindi}</td></tr>
          <tr><td>English (अंग्रेजी)</td><td>${s.english}</td></tr>
          <tr><td>Sanskrit (संस्कृत)</td><td>${s.sanskrit}</td></tr>
          <tr><td>Mathematics (गणित)</td><td>${s.math}</td></tr>
          <tr><td>Science (विज्ञान)</td><td>${s.science}</td></tr>
          <tr><td>Social Sciences (सामाजिक विज्ञान)</td><td>${s.social}</td></tr>
          <tr style="background:#f4f8fc;"><td><b>महायोग / Total</b></td><td><b>${s.total}</b></td></tr>
          <tr><td><b>परीक्षाफल / Result</b></td><td><b>${s.result}</b></td></tr>
          <tr><td><b>Category / श्रेणी</b></td><td><b>${s.category}</b></td></tr>
        </table>

        <div class="disclaimer">
          यह वास्तविक परीक्षा परिणाम तालिका नहीं है वार्षिक परीक्षा परिणाम पृथक से घोषित किए जाएंगे
        </div>

        <button class="print-btn no-print" onclick="window.print()">मार्कशीट प्रिंट करें</button>
      `;
    } else {
      area.innerHTML = `<p style="color:red; margin-top:15px;">यह रोल नंबर नहीं मिला! कृपया सही रोल नंबर (77701 - 77705) डालें।</p>`;
    }
  }
</script>

</body>
</html>
