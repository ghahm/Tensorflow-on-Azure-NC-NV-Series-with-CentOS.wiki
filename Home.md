# (1) GPU 관련 설정하기
**1. VM OS 이미지로 CentOS 선택**

**2. lspci**  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/01.jpg)  
--> NVIDIA가 잡히지 않은 것을 확인

**3. sudo yum update -y**  
****
**4. sudo reboot**

**5. lspci**  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/02.jpg)  
--> NVIDIA가 Detect된 것을 확인

**6. lsmod | grep -i "nvidia"**  
--> 아무것도 조회되지 않음

**7. lsmod | grep -i "nouveau"**  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/03.jpg)  
--> default 업데이트하면  nouveau가 잡히기 때문에 nvidia cuda나 cudnn을 이용하지 못하기 때문에 nvidia 드라이버로 바꿔줘야 한다.

**8. sudo yum install -y gcc kernel-devel-\`uname -r\`**

**9. wget http://us.download.nvidia.com/XFree86/Linux-x86_64/375.20/NVIDIA-Linux-x86_64-375.20.run (예시임 - GPU type에 따라 아래 내용을 참고하여 URL 확인)**
* 참고 : Download URL 확인하기 
* (A) http://www.nvidia.com/Download/index.aspx?lang=en-us 에서 Tesla K80 Linux 64 bit 드라이버 검색
* (B) ![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/04.jpg)
* (C) 위와 같이 옵션을 선택 한 후 "SEARCH" -> "DOWNLOAD" -> "AGREE & DOWNLOAD" 에 마우스를 올려 두면 다운로드 URL이 나타남 (또는 로컬 PC 다운로드 후 scp 로 Azure VM 으로 업로드)

**10. sudo sh ./NVIDIA-Linux-x86_64-375.20.run (예시임 - 실제 다운로드한 파일명)**
* ![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/05.jpg)  
* ![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/06.jpg)  
* ![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/07.jpg)  
* ![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/08.jpg)  
* ![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/09.jpg)  
* ![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/10.jpg)  
* (주의 : 실행 중 아래와 같은 에러가 발생할 경우 rebooting을 시도해 볼 것)  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-NV-Series-with-CentOS/blob/master/Contents/17.jpg)

**11. sudo reboot**

**12. lspci | grep -i "nvidia"**  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/11.jpg)  
--> nouveau에서  nvidia로 바뀐 것을 알 수 있음

**13. nvidia-smi -q**  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/12.jpg)

**14. uname -r**  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/13.jpg)

# (2) GPU 최적화 실행하기  
아래 단계들은 NVIDIA GPU K80을 최적화 하는 과정으로 기본적으로 클럭속도를 변화 시키는 자동 부스터 기능을 사용하는데, 이를 disable하여 고정적으로 최적의 속도를 낼 수 있도록 설정 하는 과정입니다.

**GPU 설정을 영구적으로 구성**

* sudo nvidia-smi -pm 1  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-NV-Series-with-CentOS/blob/master/Contents/14.jpg)

* sudo nvidia-smi --auto-boost-default=0  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-NV-Series-with-CentOS/blob/master/Contents/15.jpg)

* sudo nvidia-smi -ac 2505,875  
nvidia-smi -q -d SUPPORTED_CLOCKS 명령어로 지원 Clock Speed를 확인하고 위의 2505,875를 수정할 것  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-NV-Series-with-CentOS/blob/master/Contents/16.jpg)  

* 위 3가지 NVIDIA K80 GPU설정 명령어를 .bashrc에 넣어 둘 것. (Reboot후에도 로그인 시 작동)

# (3) Tensorflow 설치하기
## (3.1) Install Dev Package
**1. sudo yum update -y**  

**2. sudo yum groupinstall 'Development Tools' -y**  

**3. sudo yum install -y gcc g++ freeglut freeglut-devel gcc-c++**  

**4. sudo yum install kernel-devel**  
**5. sudo yum install kernel**  

## (3.2) Install CUDA Toolkit
**1. Toolkit Download : wget https://developer.nvidia.com/compute/cuda/8.0/prod/local_installers/cuda_8.0.44_linux-run**  

**2. sudo sh cuda_8.0.44_linux-run**  
* 모두 default 또는 yes  
* cuda sample은 /usr/local/cuda로 설정  

**3. Path 설정 (~/.bashrc)**  
* export CUDA_HOME=/usr/local/cuda-8.0  
* export PATH=$CUDA_HOME/bin:$PATH  
* export LD_LIBRARY_PATH=$CUDA_HOME/lib64:/usr/local/cuda/extras/CUPTI/lib64

## (3.3) Install Python Library
**1. sudo yum install epel-release**

**2. sudo yum update**

**3. sudo yum install -y python-devel.x86_64**

**4. sudo yum install -y python-pip**

**5. sudo yum install -y numpy scipy**

## (3.4) Install cuDNN
**1. Download** 
* Download URL : https://developer.nvidia.com/rdp/cudnn-download#a-collapseTwo 
* 로그인 후, Download cuDNN v5.1 (Jan 20, 2017), for CUDA 8.0 중, cuDNN v5.1 Library for Linux를 로컬 PC에 다운로드
* ftp 또는 scp로 서버에 upload (Terms & Conditions 동의가 필요하여 wget이나 curl로 다운로드 안됨)

**2. tar xvzf cudnn-8.0-linux-x64-v5.1-ga.tgz**

**3. sudo cp cuda/include/cudnn.h /usr/local/cuda/include**

**4. sudo cp cuda/lib64/libcudnn* /usr/local/cuda/lib64**

**5. sudo chmod a+r /usr/local/cuda/include/cudnn.h /usr/local/cuda/lib64/libcudnn***

## (3.5) Install JDK
**1. Download** 
* Download URL : http://www.oracle.com/technetwork/java/javase/downloads/index.html    
* 로그인 후, Java 8 Linux rpm 버전을 로컬 PC에 다운로드
* ftp 또는 scp로 서버에 upload (Terms & Conditions 동의가 필요하여 wget이나 curl로 다운로드 안됨) 

**2. sudo rpm -ivh jdk-[download 버전]-linux-x64.rpm**

**3. Install 확인 : ls /usr/java/jdk1.8.0_[download 버전]**

**4. .bashrc에 export JAVA_HOME=/usr/java/jdk1.8.0_[download 버전] 추가**

## (3.6) Install library archive 3.2.2
**1. wget http://libarchive.org/downloads/libarchive-3.2.2.tar.gz**

**2. tar xvzf libarchive-3.2.2.tar.gz**

**3. cd libarchive-3.2.2**

**4. ./configure**

**5. make**

**6. sudo make install**

## (3.7) Install Bazel
**1. sudo yum -y install zlib-devel**

**2. wget https://github.com/bazelbuild/bazel/releases/download/0.4.2/bazel-0.4.2-installer-linux-x86_64.sh**

**3. sh ./bazel-0.4.2-installer-linux-x86_64.sh --user**  
–user 옵션을 주면 사용자 홈 디렉토리에 생김

**4. .bashrc 파일에**  
* export PATH=”/home/[본인의 user directory]/bin:$PATH”
* source /home/[본인의 user directory]/.bazel/bin/bazel-complete.bash

## (3.8) Django  
(참조 : https://www.digitalocean.com/community/tutorials/how-to-install-the-django-web-framework-on-centos-7)

**1. sudo yum install -y python-django**

**2. django-admin --version**

**3. sudo yum install -y python-pip**

**4. sudo pip install --upgrade pip**

**5. sudo pip install Django**

**6. django-admin --version**

**7. sudo pip install virtualenv**

## (3.9) Tensorflow 설치 (PIP 로 GPU버전의 Tensorflow를 설치)  
* pip를 이용하여 tensorflow GPU 버전 설치하기 과정( https://www.tensorflow.org/versions/r0.11/get_started/os_setup.html#using-pip)   
* python 2.7버전용 tensorflow GPU버전 설치

**1. virtualenv --system-site-packages ~/tensorflow**

**2. source tensorflow/bin/activate**

**3. (tensorflow)$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow-0.11.0-cp27-none-linux_x86_64.whl**

**4. pip install --ignore-installed --upgrade $TF_BINARY_URL**

## (3.10) Python으로 tensorflow 테스트하기  
$ python  
...  
\>>> import tensorflow as tf  
I tensorflow/stream_executor/dso_loader.cc:111] successfully opened CUDA library libcublas.so locally  
I tensorflow/stream_executor/dso_loader.cc:111] successfully opened CUDA library libcudnn.so locally  
I tensorflow/stream_executor/dso_loader.cc:111] successfully opened CUDA library libcufft.so locally  
I tensorflow/stream_executor/dso_loader.cc:111] successfully opened CUDA library libcuda.so.1 locally  
I tensorflow/stream_executor/dso_loader.cc:111] successfully opened CUDA library libcurand.so locally  
\>>> hello = tf.constant('Hello, TensorFlow!')  
\>>> sess = tf.Session()  
I tensorflow/core/common_runtime/gpu/gpu_device.cc:951] Found device 0 with properties:  
name: Tesla K80  
major: 3 minor: 7 memoryClockRate (GHz) 0.8235  
pciBusID 8db5:00:00.0  
Total memory: 11.17GiB  
Free memory: 11.11GiB  
W tensorflow/stream_executor/cuda/cuda_driver.cc:572] creating context when one is currently active; existing: 0x3ce1bd0  
I tensorflow/core/common_runtime/gpu/gpu_device.cc:951] Found device 1 with properties:  
name: Tesla K80  
major: 3 minor: 7 memoryClockRate (GHz) 0.8235  
pciBusID a2dd:00:00.0  
Total memory: 11.17GiB  
Free memory: 11.11GiB  
I tensorflow/core/common_runtime/gpu/gpu_device.cc:855] cannot enable peer access from device ordinal 0 to device ordinal 1  
I tensorflow/core/common_runtime/gpu/gpu_device.cc:855] cannot enable peer access from device ordinal 1 to device ordinal 0  
I tensorflow/core/common_runtime/gpu/gpu_device.cc:972] DMA: 0 1  
I tensorflow/core/common_runtime/gpu/gpu_device.cc:982] 0:   Y N  
I tensorflow/core/common_runtime/gpu/gpu_device.cc:982] 1:   N Y  
I tensorflow/core/common_runtime/gpu/gpu_device.cc:1041] Creating TensorFlow device (/gpu:0) -> (device: 0, name: Tesla K80, pci bus id: 8db5:00:00.0)  
I tensorflow/core/common_runtime/gpu/gpu_device.cc:1041] Creating TensorFlow device (/gpu:1) -> (device: 1, name: Tesla K80, pci bus id: a2dd:00:00.0)  
\>>> print(sess.run(hello))  
Hello, TensorFlow!  
\>>> a = tf.constant(10)  
\>>> b = tf.constant(32)  
\>>> print(sess.run(a + b))  
42
\>>>