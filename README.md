# jetson-tensorrt-yolov9-edge-deployment
I deployed YOLOv9 with TensorRT INT8 on Jetson AGX Orin achieving X ms latency — a 6x reduction from FP32 — at Y% mAP retention.  I specifically examined the DLA vs GPU tradeoff on Orin. I ran the detection head's last three convolution layers in FP16 on GPU to recover mAP. The Nsight Systems trace showed H2D memory copy was X% of wall time
