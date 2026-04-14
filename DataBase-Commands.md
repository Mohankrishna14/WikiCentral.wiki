**Deleting alerts Using time stamps**

```
 DELETE FROM all_alert WHERE alert_timestamp BETWEEN '2026-03-18 17:25:32' AND '2026-03-18 17:26:38';
```

**Display Alerts**
```
SELECT * FROM all_alert LIMIT 50;
```

**Display cameras with ID**
```
select name,id from all_cam;
```
<img width="303" height="199" alt="image" src="https://github.com/user-attachments/assets/be0f1a88-458d-48a1-b0a4-3a460d20dbac" />


**Deleting Camera with ID name**
```
delete from all_cam where id=63;
```
**Deleting Alerts with Camera Name**
```
 delete from all_alert where camera_name = 'test';
```

**Json using cam id** 

```
SELECT id, CONVERT(JSON USING utf8) FROM all_cam WHERE id = 166;
```

**Setting  Site as Default in Gui**

```
UPDATE all_cam 
SET json = JSON_SET(
    CONVERT(json USING utf8), '$.site',"default");
```