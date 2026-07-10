****In Linux System Terminal****

**Step 1 :- Login (Create Session)**
```
curl -c cookie.txt -d "username=admin&password=admin" http://192.168.1.105/action/login
```
<img width="540" height="139" alt="image" src="https://github.com/user-attachments/assets/218c9897-9511-411f-ac60-68b2cc33a83f" />

Step 2:- Upload WAV

```
curl -b cookie.txt -H "Referer: http://192.168.1.105/admin/home.asp" -F "file=@output.wav" http://192.168.1.105/action/uploadwav
```
<img width="540" height="139" alt="image" src="https://github.com/user-attachments/assets/c7dc074f-77fd-40c2-8fc4-d492a8637bcf" />

Step 3:- List Uploaded WAV Files

```
curl -b cookie.txt \
-H "Content-Type: application/json" \
-d '{
"oper":"query_attr",
"file":"/mnt/config/phonesettings.xml",
"xpath":"root_phonesetting/ring/ringer"
}' \
http://192.168.1.105/cgi-bin/configs.cgi
```
<img width="581" height="211" alt="image" src="https://github.com/user-attachments/assets/51c7eb44-1c81-42ad-8b84-adb7e3994c47" />


Step 4:-


