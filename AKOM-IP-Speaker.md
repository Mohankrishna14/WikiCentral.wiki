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


Step 4:- Play Once
```
curl -b cookie.txt \
"http://192.168.1.105/cgi-bin/incontrol.cgi?oper=play&act=play&file=output.wav&mode=noloop&vol=10"
```
Play Forever (Loop)
```
curl -b cookie.txt \
"http://192.168.1.105/cgi-bin/incontrol.cgi?oper=play&act=play&file=output.wav&mode=loop&vol=10"
```
Play 5 Times

```
curl -b cookie.txt \
"http://192.168.1.105/cgi-bin/incontrol.cgi?oper=play&act=play&file=output.wav&mode=duration&count=5&vol=10"
```

Stop Playback
```
curl -b cookie.txt \
"http://192.168.1.105/cgi-bin/incontrol.cgi?oper=play&act=stop"
```

Delete Uploaded WAV

Replace id with the value returned from List Uploaded WAV Files.
```
curl -b cookie.txt \
-H "Content-Type: application/json" \
-d '{
"oper":"delete_wav",
"param":["output.wav"],
"id":["3"]
}' \
http://192.168.1.105/cgi-bin/control
```
Total Storage
```
curl -b cookie.txt \
-H "Content-Type: application/json" \
-d '{
"oper":"query",
"param":"wav_dir_size"
}' \
http://192.168.1.105/cgi-bin/infos.cgi
```
List Storage Usage

```
curl -b cookie.txt \
-H "Content-Type: application/json" \
-d '{
"oper":"query",
"param":"upload_wav_list"
}' \
http://192.168.1.105/cgi-bin/infos.cgi
```

Change Speaker IP

```
curl -b cookie.txt \
-H "Content-Type: application/json" \
-d '{
"oper":"modify",
"file":"/mnt/config/networksettings.xml",
"xpath":"root_networking/wan",
"newparam":[
{"ip_model":"0"},
{"ipv4_mode":"1"},
{"ipv4_static":"192.168.1.110"},
{"ipv4_subnet":"255.255.255.0"},
{"ipv4_gateway":"192.168.1.1"},
{"ipv4_static_dns_switch":"1"},
{"ipv4_dns_1":"192.168.1.1"},
{"ipv4_dns_2":"8.8.8.8"}
]
}' \
http://192.168.1.105/cgi-bin/configs.cgi
```
Save:
```
curl -b cookie.txt \
-H "Content-Type: application/json" \
-d '{"oper":"save"}' \
http://192.168.1.105/cgi-bin/configs.cgi
```
Reboot:

```
curl -b cookie.txt \
-H "Content-Type: application/json" \
-d '{"oper":"restart","param":"system"}' \
http://192.168.1.105/cgi-bin/configs.cgi
```









