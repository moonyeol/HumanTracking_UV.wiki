# NVIDIA JETSON TX2
본 내용은 NVIDIA Jetson TX2에 대한 정보를 포함한다.

## J17 UART 직렬통신 모듈
NVIDIA Jetson TX2의 J17 직렬통신 모듈은 `/sys/class/tty/ttyTHS2`에서 접속할 수 있다. 그러나 본 파일은 카메라 모듈과도 관계가 있으므로 제대로 작동이 되지 않으면 카메라 모듈을 제거하고 시도해 보도록 한다.
> 참조: *NVIDIA 포럼 - [tx2-uarts](https://devtalk.nvidia.com/default/topic/1001264/jetson-tx2/tx2-uarts/)*

```shell
sudo su
echo (value) > /dev/ttyTHS2
```