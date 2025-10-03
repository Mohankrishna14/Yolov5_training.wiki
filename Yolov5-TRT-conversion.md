step 1:- 
```
python export.py --weights yolov5s.pt --include onnx
```

Step 2:-
```
trtexec --onnx=yolov5s.onnx --saveEngine=yolov5s.plan --fp16
```
option

```
trtexec --onnx=yolov5m.onnx --saveEngine=yolov5m.plan --fp16 --workspace=4096
```