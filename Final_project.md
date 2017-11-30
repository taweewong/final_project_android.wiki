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
<img src="https://lh4.googleusercontent.com/2s_z0uThAeGx-y445bp52LPen2XMw2_tqq_qDPsZt40m3aBKn3IfLw5mxsYUcFUk6yDDSCK5qMb3BUmmkmkm=w1920-h918-rw" width="300"><img src="https://lh5.googleusercontent.com/bpO_SMXMzmurXzw5QPZ2IB_8p60QHRB1kJzk_B95cWKRld9O8KVQVPob_UodMD3S5NZ5iK_QTPbfJnzOZfTK=w1920-h918-rw" width="300"><img src="https://lh4.googleusercontent.com/1HJX8NZfHfhbKzttRZXUAyQO2_Kp0wwtqbjrsD-vJmZahTV-t3AOIK1sZA1e47oXqAQs0DHmq7ePLQbIuUxy=w1920-h918-rw" width="300"><img src="https://lh3.googleusercontent.com/ldMmzV3Nvga-oZqMtBOYro4HNqZGV6Ru576fBnrDNZZdF7haPEZBOmhV9d5a-F7sHHMtzUmfFnBvOKXKHCMl=w1920-h918-rw" width="300"><img src="https://lh5.googleusercontent.com/k6xdXtmyB8OeWOuQ6bn7OrIK33oj4d6J-D_lpJstRpz4_r5gWoVmyFnp1RN2Wsza9KJx6DpG93OqR3VAJkuC=w1920-h918-rw" width="300"><img src="https://lh6.googleusercontent.com/pXLePR9N5yNcDEVFFM8jMMpURQngGprCwxvo0zZJObCdAxY5otdokmT230eH3sRRqUh-Qv1FJAuC2sgP3n_Y=w1920-h918-rw" width="300">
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
## Link apk
[Download here!](https://drive.google.com/file/d/1QfAUC4fTYtIIVsBLe-YbcZ0-drzHwkJ_/view?usp=sharing)