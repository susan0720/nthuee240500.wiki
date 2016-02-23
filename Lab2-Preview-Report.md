# Topics  
* Introduce Kermit and U-boot to Nitrogen6X
* Setup TFTP server and boot with ramdisk
* Install kernel and rootfs to SD card & Login and configure network for Nitrogen6X

# Introduce Kermit and U-boot to Nitrogen6X
* Introduction  
Bootloader(引導裝載器)是用來載入核心檔案，並裝卸及給予信息到嵌入式系統的管理程式。而實驗用的U—Boot，全稱Universal Boot Loader，為ARM的標準Bootloader；Kermit 可以算是代表U-boot的一個軟體，早期(1980s)用於PC上，在作業系統與多種不同硬體的傳輸工具，他以一致的方法來傳遞高階語言等等，使用上比其餘檔案優先執行。
下載imx_usb_loader，在板子上用來驅動U-boot，且在SD card上使用U-boot寫一個二進位到快顯記憶體上。
* Related parts of our lab  
用USBOTH用來連接電腦時供應電源給板子。
用RS-232 to USB adapter時，為terminal的串接。 
SW2開關決定是否與電腦連接。
此時開兩端的terminal，當host在boot的時候，T-kermit會因為某種原因跟著一起boot，將之清除後再重新在T-kermit上boot一次，關掉與電腦的連接，再次開啟會自動boot。
* Questions about the topic or our lab  
似乎是搞懂個個名詞/元件的功能後，就OK。


# Setup TFTP server and boot with ramdisk
* Introduction  
Trivial File Transfer Protocol (TFTP)讓使用者可以取得或放置檔案到遠端主機的協議，服務kernal和Ramdisk rootfs files。
root是電腦中的管理員帳號，要以其身分執行安裝時指令需加sudo並輸入密碼取得權限。filesystem在這之外，因此每次重開上次的紀錄會被清除。
* Related parts of our lab  
以管理員身分改變配置，讓每一次開啟時都自動設定TFTP(加上start on (filesystem and net-device-up IFACE!=lo)，改好files，設定好網路得U-boot環境，傳遞到板子的DRAM。，
* Questions about the topic or our lab  
是怎麼得到路由器的IP?


# Install kernel and rootfs to SD card & Login and configure network for Nitrogen6X
* Introduction  
以板子為主機來操作平常在電腦上的事。
* Related parts of our lab  
下載檔案到SD card上，用U-boot安裝到板子上，成功的話會出現登入的介面。若無法找到IP，就要另外配置設定，設定好後便可以用板子瀏覽網頁。
* Questions about the topic or our lab  
還是不太明白dd的用處到底是甚麼?(複製檔案到SD card?)