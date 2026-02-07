
# Dự án đầu tiên
Repo này được tạo từ điện thoại
# Dự án đầu tiên
Repo này được tạo từ điện thoại.
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>AN – Trợ lý nói chậm</title>
<style>
body {
  font-family: Arial, sans-serif;
  background: #f2f4f7;
  text-align: center;
  padding: 20px;
}
h2 { margin-bottom: 5px; }
#day { color: #555; margin-bottom: 10px; }
#task {
  background: #ffffff;
  padding: 15px;
  border-radius: 12px;
  margin: 15px auto;
  max-width: 360px;
  font-size: 16px;
}
button {
  width: 90%;
  max-width: 320px;
  margin: 10px auto;
  padding: 14px;
  font-size: 16px;
  border-radius: 12px;
  border: none;
  background: #4a90e2;
  color: white;
}
#msg {
  margin-top: 20px;
  font-size: 18px;
  font-weight: bold;
}
</style>
</head>
<body>

<h2>AN – Trợ lý nói chậm</h2>
<div id="day"></div>

<div id="task"></div>

<button onclick="showMsg(1)">🗣 Tôi sắp nói</button>
<button onclick="showMsg(2)">😵 Tôi đang loạn</button>
<button onclick="showMsg(3)">🌅 Hôm nay nhắc gì</button>
<button onclick="showMsg(4)">🌙 Trước khi ngủ</button>

<div id="msg"></div>

<script>
let start = localStorage.getItem("an_start");
if (!start) {
  start = Date.now();
  localStorage.setItem("an_start", start);
}
let day = Math.floor((Date.now() - start) / (1000*60*60*24)) + 1;
if (day > 30) day = 30;

document.getElementById("day").innerText = "Ngày " + day + " / 30";

const tasks = [
  "Đứng yên 3 giây trước khi nói.",
  "Thở ra nhẹ trước khi mở miệng.",
  "Cho phép mình nói chậm, không sửa.",
  "Không kiểm soát phát âm khi đang nói.",
  "Nói ít lại, nhưng chậm.",
  "Nhìn cố định 1 điểm khi nói.",
  "Chỉ ghi nhận: hôm nay không chạy trốn.",
  "Nói từng cụm 2–3 từ.",
  "Dừng 1 nhịp giữa câu.",
  "Chấp nhận im lặng ngắn.",
  "Nói chậm hơn người đối diện.",
  "Không giải thích dài.",
  "Lặp câu đơn giản.",
  "Cơ thể đã bớt hoảng – ghi nhận.",
  "Nói 1 câu ngắn với người lạ.",
  "Giao tiếp mắt 1–2 giây.",
  "Không xin lỗi vì nói chậm.",
  "Nói dù tim còn đập.",
  "Chấp nhận vấp nhẹ.",
  "Nói chậm có chủ đích.",
  "Ghi nhận tiến bộ nhỏ.",
  "Không kiểm tra mình nói thế nào.",
  "Tin cơ thể hơn não.",
  "Giữ nhịp thở đều.",
  "Nói tự nhiên, không diễn.",
  "Không so với người khác.",
  "Tập trung nội dung, không phát âm.",
  "Nói chậm là phong cách.",
  "Không tự trách.",
  "Bạn đã phục hồi chức năng giao tiếp."
];

document.getElementById("task").innerText =
  "Việc hôm nay:\n" + tasks[day - 1];

function showMsg(type) {
  const messages = {
    1: "Chưa cần nói hay.\nThở ra trước đã.\nRồi nói chậm.",
    2: "Cơ thể đang bảo vệ bạn.\nĐứng yên 3 giây.\nKhông cần sửa gì.",
    3: "Hôm nay chỉ cần:\nchậm hơn hôm qua 5%.",
    4: "Bạn không bỏ cuộc.\nThế là đủ cho hôm nay."
  };
  document.getElementById("msg").innerText = messages[type];
}
</script>

</body>
</html>
