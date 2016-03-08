### Network file systems 
* **Introduction**  
 Network file system是一個檔案伺服器，可以透過網路讓不同主機或作業系統分享檔案，就像是遠端目錄是本地端硬碟中的一個partition。不過NFC是隨機產生傳輸埠口，我們需要使用遠端程序呼叫(Remote Procedure Call, RPC)的協定來取得NFS的埠口資訊，因為NFS每啟動一種功能就會主動向RPC註冊，所以當用戶端向RPC請求時，他只要找到功能符合的對應埠口，就可以回報回去，之後用戶端就可以正確連線了。由此可知，啟動NFS前RPC必須先啟動，因此NFS可說是RPC server的一種。  
 相似模式的還有NIS(network information service)，也是要先和RPC註冊。NIS:一台主機管理多台主機的使用者帳號密碼。  
* **Related parts of our lab**  
 U-boot相關檔案放在電腦裡，用NFS來開機，解決用SD卡開機容易損壞的問題，再boot板子後，用kermit控制板子上的相機，或是使用網路攝影機，最後在電腦上看到影像結果。  
* **Questions about the topic or our lab**  
 每次實驗中都會出現的uImage是甚麼?作用是甚麼呢?   