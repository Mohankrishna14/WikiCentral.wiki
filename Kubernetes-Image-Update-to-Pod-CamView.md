Step 1: On the host, turn the dummy container into a new image. Use a new tag, for example Rtmp_dsal_0.3:
```
sudo nerdctl -n k8s.io commit dummy deepsightailabs/rpi_image:Rtmp_dsal_0.3
sudo nerdctl -n k8s.io images | grep rpi_image
```

Step 2: Point the deployment at the new image. This restarts the pod:
```
kubectl set image deploy/camview camview=deepsightailabs/rpi_image:Rtmp_dsal_0.3
kubectl rollout status deploy/camview
kubectl get pods -l app=camview
```

Step 3: Wait about 2–3 minutes, then check:
```
kubectl exec deploy/camview -- bash -c 'ss -ltn | grep -E ":3000|:8000"'
```
When both ports show up, open the dashboard and press Ctrl+F5.


Step 4: Clean up the dummy container:
```
sudo nerdctl -n k8s.io rm -f dummy
```

Step 5: push to Docker Hub as a backup or for the .126 device:
```
sudo nerdctl -n k8s.io push deepsightailabs/rpi_image:Rtmp_dsal_0.3
```