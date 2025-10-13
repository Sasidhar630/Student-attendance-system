<!DOCTYPE html>
<html>
<head>
  <title>Student Attendance System (With Report & Download)</title>
  <style>
    body {
      font-family: Arial;
      background-color: #f2f2f2;
      margin: 0;
      padding: 20px;
    }
    h2 {
      text-align: center;
      color: #333;
    }
    table {
      width: 85%;
      margin: 20px auto;
      border-collapse: collapse;
      background: #fff;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    th, td {
      padding: 10px;
      text-align: center;
      border: 1px solid #ddd;
    }
    th {
      background-color: #007bff;
      color: white;
    }
    button {
      background-color: #28a745;
      color: white;
      border: none;
      padding: 8px 12px;
      cursor: pointer;
      border-radius: 4px;
      margin: 2px;
    }
    button.absent {
      background-color: #dc3545;
    }
    button:hover {
      opacity: 0.9;
    }
    .reset-btn, .report-btn, .download-btn {
      display: block;
      margin: 15px auto;
      font-size: 16px;
      padding: 10px 20px;
      border-radius: 6px;
      border: none;
      cursor: pointer;
      color: white;
    }
    .reset-btn { background-color: #ff9800; }
    .reset-btn:hover { background-color: #e68900; }
    .report-btn { background-color: #673ab7; }
    .report-btn:hover { background-color: #512da8; }
    .download-btn { background-color: #009688; }
    .download-btn:hover { background-color: #00796b; }
    .date-container {
      text-align: center;
      margin-top: 10px;
    }
    input[type="date"] {
      padding: 5px;
      font-size: 16px;
    }
    #reportSection {
      display: none;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <h2>📅 Student Attendance System (With Report & Download)</h2>

  <div class="date-container">
    <label><b>Select Date:</b></label>
    <input type="date" id="attendanceDate" />
    <button onclick="loadTable()">Load</button>
  </div>

  <button class="reset-btn" onclick="resetAttendance()">Reset All Attendance</button>
  <button class="report-btn" onclick="toggleReport()">View Attendance Report</button>

  <!-- Attendance Table -->
  <table>
    <thead>
      <tr>
        <th>Roll No</th>
        <th>Name</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody id="studentTable"></tbody>
  </table>

  <!-- Report Section -->
  <div id="reportSection">
    <h3 style="text-align:center;">📊 Attendance Report</h3>
    <button class="download-btn" onclick="downloadReport()">⬇️ Download Report (CSV)</button>
    <table id="reportTable">
      <thead>
        <tr>
          <th>Date</th>
          <th>Roll No</th>
          <th>Name</th>
          <th>Status</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </div>

  <script>
    const students = [
      { roll: 1, name: "Ravi Kumar" },
      { roll: 2, name: "Sita Rani" },
      { roll: 3, name: "Arun Patel" },
      { roll: 4, name: "Lalitha Devi" },
      { roll: 5, name: "Rahul Singh" }
    ];

    const table = document.getElementById("studentTable");
    const dateInput = document.getElementById("attendanceDate");
    const reportSection = document.getElementById("reportSection");
    const reportTable = document.getElementById("reportTable").querySelector("tbody");

    const today = new Date().toISOString().split("T")[0];
    dateInput.value = today;

    function loadTable() {
      table.innerHTML = "";
      const selectedDate = dateInput.value;
      const allAttendance = JSON.parse(localStorage.getItem("attendanceRecords")) || {};
      const attendance = allAttendance[selectedDate] || {};

      students.forEach(student => {
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td>${student.roll}</td>
          <td>${student.name}</td>
          <td id="status-${student.roll}">
            ${attendance[student.roll]
              ? `<b style="color:${attendance[student.roll]==='Present'?'green':'red'}">${attendance[student.roll]}</b>`
              : `
                <button onclick="markAttendance(${student.roll}, 'Present')">Present</button>
                <button class='absent' onclick="markAttendance(${student.roll}, 'Absent')">Absent</button>
              `
            }
          </td>
        `;
        table.appendChild(tr);
      });
    }

    function markAttendance(roll, status) {
      const selectedDate = dateInput.value;
      const allAttendance = JSON.parse(localStorage.getItem("attendanceRecords")) || {};
      if (!allAttendance[selectedDate]) allAttendance[selectedDate] = {};

      allAttendance[selectedDate][roll] = status;
      localStorage.setItem("attendanceRecords", JSON.stringify(allAttendance));
      loadTable();
    }

    function resetAttendance() {
      if (confirm("Are you sure you want to delete ALL attendance records?")) {
        localStorage.removeItem("attendanceRecords");
        loadTable();
        reportSection.style.display = "none";
      }
    }

    function toggleReport() {
      if (reportSection.style.display === "none") {
        showReport();
        reportSection.style.display = "block";
      } else {
        reportSection.style.display = "none";
      }
    }

    function showReport() {
      reportTable.innerHTML = "";
      const allAttendance = JSON.parse(localStorage.getItem("attendanceRecords")) || {};

      Object.keys(allAttendance).forEach(date => {
        const daily = allAttendance[date];
        students.forEach(student => {
          const status = daily[student.roll] || "Not Marked";
          const tr = document.createElement("tr");
          tr.innerHTML = `
            <td>${date}</td>
            <td>${student.roll}</td>
            <td>${student.name}</td>
            <td style="color:${status==='Present'?'green':status==='Absent'?'red':'gray'}">${status}</td>
          `;
          reportTable.appendChild(tr);
        });
      });
    }

    // Download CSV file
    function downloadReport() {
      const allAttendance = JSON.parse(localStorage.getItem("attendanceRecords")) || {};
      let csv = "Date,Roll No,Name,Status\n";

      Object.keys(allAttendance).forEach(date => {
        const daily = allAttendance[date];
        students.forEach(student => {
          const status = daily[student.roll] || "Not Marked";
          csv += `${date},${student.roll},${student.name},${status}\n`;
        });
      });

      // Create and download file
      const blob = new Blob([csv], { type: "text/csv" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "Attendance_Report.csv";
      a.click();
      URL.revokeObjectURL(url);
    }

    loadTable();
  </script>
</body>
</html>
