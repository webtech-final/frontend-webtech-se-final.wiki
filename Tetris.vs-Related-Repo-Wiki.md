# Related Repo
https://github.com/webtech-final

https://github.com/webtech-final/frontend-webtech-se-final

https://github.com/webtech-final/backend-webtech-se-final

https://github.com/webtech-final/backend-tetris-websocket

# Product

ในส่วนของ product พวกเราจะมีการสร้าง personas, UI flows ที่ https://miro.com/app/board/o9J_lzIB8Sw=/

## Personas
![personas](https://cdn.discordapp.com/attachments/879655207531847730/906909238050304030/My_First_Board.jpg)

## UI Flows
![UI flows](https://cdn.discordapp.com/attachments/879655207531847730/906909490971029534/My_First_Board1.jpg)

## Integration Testing (FrontEnd)

[GitHub](https://github.com/webtech-final/frontend-webtech-se-final) | frontend-webtech-se-final

ทดสอบว่าหน้าเว็บไซต์แสดงข้อมูลตามที่เราต้องการไหม

ตัวอย่าง

![jest test function](https://cdn.discordapp.com/attachments/879655207531847730/907367907997138964/Untitled.png)

Function แรกเป็นการ test ว่าหาก user ยังไม่ได้ login จะไม่แสดง Chat

Function ที่สองเป็นการ test ว่าหาก user login แล้ว จะแสดง Chat

![](https://cdn.discordapp.com/attachments/879655207531847730/907368702079557682/Untitled2.png)

![](https://media.discordapp.net/attachments/879655207531847730/907368706299027456/Untitled1.png?width=723&height=676)

วิธีการ run test
1. clone repo
2. npm install
3. npm run test

ถ้าหาก run test ผ่าน จะถึงรูปแบบนี้

![](https://media.discordapp.net/attachments/879655207531847730/907370050925776966/Untitled3.png)

## Feature Testing (BackEnd)

[GitHub](https://github.com/webtech-final/backend-webtech-se-final) | backend-tetris-se-websocket

ทดสอบเว็บไซต์ (สำหรับ Admin) โดยใช้ Feature Testing ของ Laravel

สำหรับทดสอบการเข้าถึงส่วนต่าง ๆ ภายในเว็บไซต์ เช่น Login, Item, PointRate

![BackEnd Feature Testing](https://cdn.discordapp.com/attachments/879655207531847730/907024219093762088/unknown.png)

ตัวอย่าง Method ทดสอบอันที่ 1

ขณะที่ Login เมื่อเข้าถึงเว็บไซต์ด้วยลิงค์ http://35.198.217.27:8000/

เว็บไซต์จะต้อง Redirect ไปที่ http://35.198.217.27:8000/items

![test_access_slash_path()](https://cdn.discordapp.com/attachments/879655207531847730/907028434935513148/unknown.png)

ตัวอย่าง Method ทดสอบอันที่ 2

ขณะที่ยังไม่ได้ทำการ Login เมื่อเข้าถึงเว็บไซต์ด้วยลิงค์ http://35.198.217.27:8000/login

เว็บไซต์จะต้อง Response ด้วย HTTP status codes 200

![test_access_login_page_with_no_auth()](https://cdn.discordapp.com/attachments/879655207531847730/907032476323569745/unknown.png)

# Process

https://tetris-vs.atlassian.net/jira/software/projects/TV/boards/1

ในส่วนของ burn down chart ที่ถูกจะเป็นดังรูปด้านล่าง
![burn down chart](https://cdn.discordapp.com/attachments/879655207531847730/905474256052293682/burn_down_chart.png)