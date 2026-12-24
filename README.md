# SBR2570
ข้อมูลทั่วไป

## Cloud Run

Container รับพอร์ตจากตัวแปร `PORT` ที่ Cloud Run กำหนด โดยมีค่าเริ่มต้น 8080:

```bash
docker build -t sbr-api .
docker run --rm -p 8080:8080 -e PORT=8080 sbr-api
curl http://localhost:8080/health
```
