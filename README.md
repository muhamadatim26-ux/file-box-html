# file-box-html
second day of learning html
[index.html](https://github.com/user-attachments/files/23263048/index.html)<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>Learnig a Titlebox HTML</title>
    <style>
      body {
        font-family: arial, sans-serif;
        background: #f0f8ff;
        text-align: center;
      }

      .container {
        display: flex;
        justify-content: space-around;
        align-items: center;
        background: #00e5ff;
        padding: 20px;
        height: 200px;
        border-radius: 12px;
      }

      .box {
        background: #00796b;
        color: white;
        padding: 30px;
        border-radius: 10px;
        flex: 1;
        margin: 10px;
      }

    </style>
  </head>
  <body>
    <h1>Belajar Flexbox</h1>
    <div class="container">
      <div class="box">Box1</div>
      <div class="box">Box2</div>
      <div class="box">Box3</div>
    </div>
  </body>
</html>

