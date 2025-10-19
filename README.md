# kien-12a4
Thông tin cá nhân
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thông tin cá nhân - Nguyễn Trí Kiên</title>
    <style>
        /* CSS cho trang web */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 20px;
            background-color: #f4f4f9;
            color: #333;
            line-height: 1.6;
        }

        .container {
            max-width: 800px;
            margin: auto;
            background: #fff;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
        }

        h1 {
            text-align: center;
            color: #2c3e50;
            border-bottom: 2px solid #3498db;
            padding-bottom: 10px;
            margin-bottom: 20px;
        }

        .profile-section {
            display: flex;
            flex-direction: column;
            align-items: center;
            margin-bottom: 30px;
        }

        .profile-image {
            width: 200px;
            height: 200px;
            border-radius: 50%; /* Làm cho ảnh tròn */
            object-fit: cover;
            border: 5px solid #3499db;
            margin-bottom: 15px;
        }

        .info-list {
            list-style: none;
            padding: 0;
            width: 100%;
            max-width: 400px;
        }

        .info-list li {
            background: #ecf0f1;
            margin-bottom: 10px;
            padding: 12px;
            border-radius: 5px;
            border-left: 5px solid #3498db;
            font-size: 1.1em;
        }

        .info-list strong {
            display: inline-block;
            width: 80px;
            color: #2c3e50;
        }

        .class-info {
            text-align: center;
            font-size: 1.2em;
            color: #d35400;
            font-weight: bold;
            margin-top: -10px;
            margin-bottom: 20px;
        }

        /* Responsive design */
        @media (max-width: 600px) {
            .container {
                padding: 20px;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Thông tin cá nhân</h1>

        <div class="profile-section">
            <img src="1000020507.jpg" alt="Ảnh chân dung Nguyễn Trí Kiên" class="profile-image">

            <h2>Nguyễn Trí Kiên</h2>
            <p class="class-info">Lớp 12A4</p>
        </div>

        <ul class="info-list">
            <li><strong>Tên:</strong> Nguyễn Trí Kiên</li>
            <li><strong>Ngày sinh:</strong> 07 tháng 04 năm 2007</li>
            <li><strong>Gmail:</strong> kienpyke009@gmail.com</li>
            <li><strong>SĐT:</strong> 0334846712</li>
            <li><strong>Địa chỉ:</strong> tổ 8, ấp Láng Găng, xã Bình Châu, tp. HCM</li>
        </ul>

    </div>

</body>
</html>
