# (1) GPU 관련 설정하기
**1. VM OS 이미지로 CentOS 선택**

**2. lspci**  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/01.jpg)  
--> NVIDIA가 잡히지 않은 것을 확인

**3. sudo yum update -y**  

**4. sudo reboot**

**5. lspci**  
![](https://github.com/ghahm/Tensorflow-on-Azure-NC-Series-with-CentOS/blob/master/Contents/02.jpg)  
--> NVIDIA가 Detect된 것을 확인

**6. lsmod | grep -i "nvidia"**  
--> 아무것도 조회되지 않음

**7. lsmod | grep -i "nouveau"**

