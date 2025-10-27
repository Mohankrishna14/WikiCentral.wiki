
1. get the models and create `config.json` file 


`config.json`
```
{
    "model_config_list": [
        {
            "config": {
                "name": "model1",
                "base_path": "/models/model1",
                "plugin_config": {
                    
                        "INFERENCE_NUM_THREADS":"2",
                        "ENABLE_CPU_RESERVATION": "true",
                        "ENABLE_CPU_PINNING": "true"
                }
                }
            }
    ]
}
```
2. create a directory called `models` and place models in the below structure

```plaintext
models
└── model1
    └── 1
        ├── model.bin
        ├── model.xml
        └── model.mapping
```

3. navigate to `models` diretory and run the openvino container :
```
cd 
cd models
sudo docker run --rm --shm-size=3g --cpus=3 --memory=3g --ulimit memlock=-1 --ulimit stack=67108864 --name openvino_model_server -v $(pwd):/models -p 900:9000 -p 811:8000 openvino/model_server:latest --config_path /models/config.json --port 9000 --rest_port 8000 --log_level DEBUG
```
![image](https://github.com/user-attachments/assets/bbbc7586-93e5-4c11-bda0-a4189fa60e0a)


4. Create the benchmark image and container : 
```
git clone https://github.com/openvinotoolkit/model_server.git
cd model_server/demos/benchmark/python
docker build . -t benchmark_client
```

5. Run benchmarking using `benchmark client` on the models loaded on openvino 
```
docker run --network host benchmark_client -a localhost -r 811 -m model1 -p 900 -t 20 -u 2 -w 10 -ps
```
![image](https://github.com/user-attachments/assets/e2c36ac9-e578-4658-84f7-3854a464fecb)

6. Check the Docker stats:
```
docker stats $(docker ps -q --filter name=openvino_model_server)
```

![image](https://github.com/user-attachments/assets/9cc0a8a0-05a7-45cf-9d99-8fdcc661e0f8)


