# Final Project
## ความสามารถของ App
* Login ด้วย Facebook
* สร้าง Project
* แก้ไขชื่อ Project
* ชวนเพื่อนเข้า Project
* เพิ่ม backlog item
* แก้ไข backlog item
* ลบ backlog item
* ย้ายตำแหน่ง backlog item
* เพิ่ม task ลง todo, doing หรือ done
* แก้ไข task
* ลบ task
* ย้ายตำแหน่ง task ในหมวดเดียวกัน
* update backlog item กับ task ของทุกคนในกลุ่มแบบ real time
## Interface!
<img src="https://github.com/taweewong/final_project_android/blob/master/interface/Screenshot_20171130-230217.png" width="300">
<img src="https://github.com/taweewong/final_project_android/blob/master/interface/Screenshot_20171130-233200.png" width="300">
<img src="https://github.com/taweewong/final_project_android/blob/master/interface/Screenshot_20171130-233316.png" width="300">
<img src="https://github.com/taweewong/final_project_android/blob/master/interface/Screenshot_20171130-233323.png" width="300">
<img src="https://github.com/taweewong/final_project_android/blob/master/interface/Screenshot_20171130-233344.png" width="300">
<img src="https://github.com/taweewong/final_project_android/blob/master/interface/Screenshot_20171130-233501.png" width="300">
<img src="https://github.com/taweewong/final_project_android/blob/master/interface/Screenshot_20171130-233507.png" width="300">
<img src="https://github.com/taweewong/final_project_android/blob/master/interface/Screenshot_20171130-233642.png" width="300">
<img src="https://github.com/taweewong/final_project_android/blob/master/interface/Screenshot_20171130-233647.png" width="300">
<img src="https://github.com/taweewong/final_project_android/blob/master/interface/Screenshot_20171130-233653.png" width="300">

## Api
ใช้ Firebase ในการจัดการฐานข้อมูล
### Base URL  
https://teamtaskboard.firebaseio.com/
### Parameter 
GET users/< userId >.json
```
{
    "email": "oat_taweewong@hotmail.com",
    "firstName": "Oat'Tawee",
    "lastName": "Tocharoen",
    "projects": [
        "-L-Cl2yrKKBJ1KMQrm1E",
        "-L-Cl7oToDrM6JI50rri",
        "-L-ClGMisCNy8NiADxzQ"
    ],
    "userId": "pGB4BZG01sOPCndgHMMhqWgMl5s2"
}
```
GET projects/< projecId >.json
```
{
    "backlogItems": [
        {
            "id": "-L-ClmXn-vS7pDoXx9xt",
            "tasks": {
                "todoTasks": [
                    {
                        "description": "design ui",
                        "id": "-L-Cm94xo1su7-M4SvxU",
                        "title": "Design Login page"
                    },
                    {
                        "description": "make new bg",
                        "id": "-L-CmNCzKduPC5d892a5",
                        "title": "Add login image bg"
                    }
                ]
            },
            "title": "Login Page"
        },
        {
            "id": "-L-ClseSmWAHKWCmamZd",
            "title": "Register Page"
        },
        {
            "id": "-L-ClxuDVF2a_moRqD6w",
            "title": "Invite Function"
        },
        {
            "id": "-L-ClzolEy4m1SeeVAaM",
            "title": "Review code"
        }
    ],
    "members": [
        "pGB4BZG01sOPCndgHMMhqWgMl5s2",
        "Po9fOAANdRWCPq5rwLmPSo7gL723"
    ],
    "name": "Agile Task Board",
    "projectId": "-L-ClGMisCNy8NiADxzQ"
}
```
## Video presentation + review + monket test
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/f-MAGM9sCjw/0.jpg)](https://www.youtube.com/watch?v=f-MAGM9sCjw)

## Link apk
[Download here!](https://drive.google.com/file/d/1QfAUC4fTYtIIVsBLe-YbcZ0-drzHwkJ_/view?usp=sharing)