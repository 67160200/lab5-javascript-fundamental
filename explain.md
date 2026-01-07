หลักการพื้นฐานก่อน

สิ่งสำคัญที่ต้องรู้คือ

👉 JavaScript ทำงานจากบนลงล่าง ทีละบรรทัด
👉 ทุกครั้งที่เจอ console.log() จะ พิมพ์ข้อความออกทางหน้าจอ Terminal

เวลาเราใช้คำสั่ง

node ชื่อไฟล์.js

Node.js จะรันโค้ดในไฟล์นั้นทั้งหมด แล้วแสดงผลที่สั่ง console.log

Activity 1: Variables & Data Types

ไฟล์: 01-variables.js

โค้ดทำอะไร

ประกาศตัวแปรด้วย const และ let

เก็บข้อมูลหลายชนิด (number, string, boolean, array, object)

แสดงค่าออกมาด้วย console.log

ตัวอย่าง
const MAX_USERS = 100;
console.log("MAX_USERS:", MAX_USERS);

ทำไมแสดงผลแบบนี้

MAX_USERS เก็บค่า 100

console.log พิมพ์ข้อความ + ค่าตัวแปร

📌 ผลลัพธ์

MAX_USERS: 100

Activity 2: Functions & Arrow Functions

ไฟล์: 02-functions.js

แนวคิดสำคัญ

Function = ชุดคำสั่งที่เรียกใช้ซ้ำได้

ฟังก์ชัน คืนค่า (return) แล้ว console.log นำค่ามาแสดง

ตัวอย่าง
function greet(name) {
return `Hello, ${name}!`;
}

console.log(greet("John"));

ลำดับการทำงาน

เรียก greet("John")

ฟังก์ชัน return "Hello, John!"

console.log แสดงผล

📌 ผลลัพธ์

Hello, John!

Activity 3: Control Flow & Logic

ไฟล์: 03-control-flow.js

แนวคิด

ใช้ if / else และ switch เพื่อตัดสินใจ

โค้ดจะเลือกทำ แค่เงื่อนไขที่เป็นจริง

ตัวอย่าง
function checkAge(age) {
if (age < 13) return "Child";
else if (age < 18) return "Teenager";
else return "Adult";
}

console.log(checkAge(15));

การทำงาน

age = 15

เข้าเงื่อนไข age < 18

return "Teenager"

📌 ผลลัพธ์

Teenager

Activity 4: Loops & Array Methods

ไฟล์: 04-loops.js

แนวคิดสำคัญ

Loop = ทำซ้ำ

map → แปลงข้อมูล

filter → คัดกรอง

reduce → รวมค่า

ตัวอย่าง
const numbers = [1,2,3,4,5];
const doubled = numbers.map(n => n \* 2);
console.log(doubled);

การทำงาน

วนทีละตัว: 1,2,3,4,5

คูณ 2 ทุกตัว

สร้าง array ใหม่

📌 ผลลัพธ์

[2, 4, 6, 8, 10]

Activity 5: Quiz Application (สำคัญที่สุด)

ไฟล์: 05-integration.js

อันนี้คือ การรวมทุกอย่างเข้าด้วยกัน

1️⃣ เตรียมข้อมูลคำถาม
const quizzes = [
{
question: "What is 5 + 3?",
options: ["8", "7", "6", "9"],
correctAnswer: 0
}
];

correctAnswer คือ ตำแหน่ง index ของคำตอบที่ถูก

2️⃣ สุ่มคำตอบผู้ใช้
const userAnswer = Math.floor(Math.random() \* 4);

สุ่มเลข 0–3

เปรียบเทียบกับคำตอบที่ถูก

const isCorrect = userAnswer === quiz.correctAnswer;

3️⃣ เก็บผลลัพธ์ลง array
results.push({
questionNum: index + 1,
userAnswer: quiz.options[userAnswer],
correctAnswer: quiz.options[quiz.correctAnswer],
isCorrect
});

📌 ตอนนี้ results เก็บข้อมูลทุกข้อแล้ว

4️⃣ แสดงผลทีละข้อ
results.forEach(result => {
console.log(`Q${result.questionNum}: ${result.question}`);
});

วนแสดงคำถาม

แสดงว่าถูกหรือผิด

📌 ตัวอย่างผลลัพธ์

Q1: What is 5 + 3?
Your answer: 7
Correct answer: 8
❌ WRONG

5️⃣ คำนวณคะแนน
const correctCount = results.filter(r => r.isCorrect).length;
const score = (correctCount / results.length) \* 100;

นับจำนวนที่ถูก

คิดเป็นเปอร์เซ็นต์

6️⃣ ตัดเกรด
if (score >= 90) grade = "A";
else if (score >= 80) grade = "B";
...

📌 แสดงผล

FINAL SCORE: 3/5 (60%)
GRADE: D
