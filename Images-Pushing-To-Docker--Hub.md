*Step:-1*

```
docker tag ubuntu:22.04 deepsightailabs/rpi_image:zenDNN_model_conversion
```
<img width="1029" height="272" alt="image" src="https://github.com/user-attachments/assets/660c9aef-bc1e-4523-8b0a-6b6211f8da44" />

*Step:-2*

```
docker commit 4a29c0719275 deepsightailabs/rpi_image:zenDNN_model_conversion
```
<img width="1549" height="155" alt="image" src="https://github.com/user-attachments/assets/2c89f7a6-20ce-43bc-924a-db0bd90bd6c2" />


*Step:-3*

```
docker run -dit --shm-size=16g --name mohan_zenDNN deepsightailabs/rpi_image:zenDNN_model_conversion
```
<img width="1265" height="105" alt="image" src="https://github.com/user-attachments/assets/8386bc42-c55a-485a-b153-ed57fbe61a41" />


*Step:-4*

```
 docker push deepsightailabs/rpi_image:zenDNN_model_conversion
```
