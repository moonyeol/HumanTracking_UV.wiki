시리얼 통신 정리
(http://neosrtos.com/docs/posix_api/termios.html)
(http://forum.falinux.com/zbxe/index.php?document_srl=408456&mid=C_LIB)
(http://man7.org/linux/man-pages/man3/termios.3.html)

(https://m.blog.naver.com/PostView.nhn?blogId=dog9230&logNo=35543543&proxyReferer=https%3A%2F%2Fwww.google.com%2F)
tcgetattr(int fildes(터미널 파일 기술자),


struct termios *termios_p(터미널 속성을 저장할 주소) )

open()
O_RDONLY	읽기 전용응로 열기
O_WRONLY	쓰기 전용으로 열기
O_RDWR	읽기와 쓰기가 모두 가능

O_CREAT	
해당 파일이 없으면 생성합니다.

O_CREATE 가 아니라 끝에 E가 없는 O_CREAT 입니다.

O_CREAT로 파일을 생성하게 된다면 파일의 접근권한을 지정하기 위해 접근 권한 값을 추가해야 합니다.

open( "jwmx", O_WRONLY | OCREAT, 0644);

O_EXCL	
O_CREAT를 사용했을 때, 파일이 이미 있어도 열기가 가능하여 쓰기를 하면 이전 내용이 사라집니다.

O_CREAT를 사용할 때, O_EXCL를 함께 사용하면, 이미 파일이 있을 때에는 open() 되지 않아 이전 파일을 보존할 수 있습니다.

fd = open( "./test.txt", O_WRONLY | O_CREAT | O_EXCL, 0644)

즉, 이렇게 O_EXCL을 함께 사용하면, 파일이 없을 경우에는 O_CREAT 영향을 받아 쓰기 전용의 파일이 생성하고, 파일이 이미 존재하면 open()이 실패됩니다.

O_TRUNC	기존의 파일 내용을 모두 삭제합니다.
O_APPEND	파일을 추가하여 쓰기가 되도록 open 후에 쓰기 포인터가 파일의 끝에 위치하게 됩니다.
O_NOCITTY	열기 대상이 터미널일 경우, 이 터미널이 플로그램의 제어 터미널로 할당하지 않습니다.
O_NONBLOCK	읽을 내용이 없을 때에는 읽을 내용이 있을 때까지 기다리지 않고 바로 복귀합니다.
O_SYNC	쓰기를 할 때, 실제 쓰기가 완료될 때 까지 기다립니다. 즉, 물리적으로 쓰기가 완료되어야 복귀하게 됩니다.
fcntl..h
형태	int open (const char *FILENAME, int FLAGS[, mode_t MODE])
인수	char *FILENAME	대상 파일 이름
int FLAGS	파일에 대한 열기 옵션
[, mode_t MODE]	O_CREAT 옵션 사용에 의해 파일이 생성될 때 지정되는 파일 접근 권한
반환	int	정상으로 open했다면 파일 디스크립터의 양의 정수 값. 실패하면 -1을 반환

Jetson TX2 Bluetooth : (https://devtalk.nvidia.com/default/topic/1028374/jetson-tx2-bluetooth-device-management/)

Socket : (https://nroses-taek.tistory.com/95)