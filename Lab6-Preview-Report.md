
### Root file system build tools (do not limited to Linux or Yocto)
* **Introduction**  
   
    1.Yocto project : 是一個linux fundation的團隊，這個計劃的目標在於創造出可以提供嵌入式linux發行版的軟體工具，以改善軟體發展流程。後來與OpenEmbedded計劃結合，以OpenEmbedded-Core計劃作為計劃的另一個名稱。提供跨平台工具(interoperable tools)、元數據(metadata)以及流程以利於快速和可複製的開發Linux嵌入式系統。     
  
    2.openwrt : 是一個操作系統（特別是，一個嵌入式操作系統）的基礎上Linux內核，主要在用於嵌入式設備來路由網絡流量。其主要成分是Linux內核，UTIL-linux的，uClibc的或MUSL，[5]和BusyBox的。所有組件已經針對大小進行了優化，要足夠小，裝配到在家用路由器有限的可用存儲和內存。可以再不同的設備上運行。特點是有可寫的根文件系統，使用戶可以添加，刪除或修改任何文件。這是通過使用完成overlayfs以覆蓋只讀壓縮的squashfs文件，與可寫系統JFFS2在文件系統寫入時複製的方式。JFFS2支持Flash 的磨損均衡。   
  
    3.buildroot : 是一套Makefile文件和補丁程序，簡化並自動化構建一個完整的，可啟動的過程中的Linux對環境的嵌入式系統，同時採用交叉編譯，以便建立一個基於Linux開發系統上的多個目標平台。buildroot可以自動建立所需的交叉編譯工具鏈，創建一個根文件系統，編譯Linux內核圖像，並產生一個啟動加載器為目標的嵌入式系統，或者它可以執行這些步驟的任何獨立組合。例如，已安裝的交叉編譯工具鏈可以獨立使用，同時Buildroot裡面只創建根文件系統。   

* **Related parts of our lab**  
 利用Yocto Project提供的open source建立新的root file system。  
* **Questions about the topic or our lab**   
 對git還是很不了解。 
* **Reference**  
1.https://en.wikipedia.org/wiki/OpenWrt#Web_interface  
2.https://en.wikipedia.org/wiki/Buildroot