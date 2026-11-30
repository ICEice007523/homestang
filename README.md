<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>กรวิชญ์ ขำระหงษ์</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  body {
    margin: 0;
    min-height: 100vh;
    background: #d1fae5;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1rem;
    box-sizing: border-box;
    font-family: 'Noto Sans Thai', sans-serif;
  }
  .card {
    background: #fff;
    width: 100%;
    max-width: 36rem;
    border-radius: 1.5rem;
    box-shadow: 0 20px 40px rgba(0,0,0,.12);
    overflow: hidden;
    border: 1px solid #f1f5f9;
  }
  .banner {
    height: 8rem;
    background: linear-gradient(to right, #2563eb, #4f46e5);
  }
  .content { padding: 0 1.5rem 2rem; text-align: center; }
  .avatar-box {
    height: 7rem;            /* กันชื่อทับ แม้รูปจะโหลดไม่ขึ้น */
    margin-top: -3.5rem;
    margin-bottom: 1rem;
    display: flex;
    justify-content: center;
  }
  .avatar {
    width: 7rem;
    height: 7rem;
    border-radius: 50%;
    object-fit: cover;
    border: 4px solid #fff;
    box-shadow: 0 4px 8px rgba(0,0,0,.15);
    background: #fef3c7;
  }
  h1 { font-size: 1.5rem; font-weight: 700; color: #1e293b; margin: 0; }
  .role { color: #2563eb; font-weight: 500; font-size: .875rem; margin: .25rem 0 0; }
  .class { color: #94a3b8; font-size: .75rem; margin: .125rem 0 0; }
  hr { margin: 1.5rem 0 0; border: 0; border-top: 1px solid #f1f5f9; }
</style>
</head>
<body>

  <div class="card">
    <div class="banner"></div>
    <div class="content">
      <div class="avatar-box">
        <img class="avatar" src="works/profile.png" alt="รูปโปรไฟล์" width="112" height="112">
      </div>
      <h1>กรวิชญ์ ขำระหงษ์ (ตัง)</h1>
      <p class="role">นักศึกษา แผนกวิชาเทคโนโลยีสารสนเทศ</p>
      <p class="class">ระดับชั้น ปวช.2/1 | วิทยาลัยอาชีวศึกษาพิษณุโลก</p>
      <hr>
    </div>
  </div>

</body>
</html>
