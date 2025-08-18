##  STEP-1 

```
docker run --gpus all --memory="16g" --shm-size="16g" -dit --name openvino_container -v /media/dsal/621c5bf7-05a4-4355-9891-81704f61f8bd/home:/root/common_files deepsightailabs/rpi_image:openvino_container
```

##  STEP-2

```
docker exec -it openvino_container bash
```

##  STEP-3 

```
conda activate base 
```