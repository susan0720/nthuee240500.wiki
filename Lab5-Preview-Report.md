

### Topics
* Accelerometers 
* Web framework like ruby on rails, django, etc. 

### Accelerometer
* **Introduction**  
 加速度感測器是用來感測加速度的，我們平常靜止站在地球上，雖然相對於地球沒有速度，但有一重力mg將我們向下拉，此時的測量值為1g的加速度，只有在自由落體時的測量值會為零，因此，加速度感應器無法判別是在有空氣阻力的情況下落下速度達到終端速度，還是靜止沒有運動。
加速度感測器是最簡單的MEMS裝置，有時只由一個懸臂和一個重鎚組成，利用撓曲和電路來測量加速度。MEMS加速度感應器可以測量幾千個G的幅度，單軸、二軸、三軸都可以。  
 應用層面 : 穩定航行中的飛機，在有旋轉螢幕功能的手機或平板中，可以讓影像的方向正確，或是在旋轉的機器中感測震動。 :+1: 

* **Related parts of our lab**  
 建構一個包含Nitrogen6 、一個有三軸加速度感測器的為控制板FRDM-KL25Z、一個用來取得即時資訊的httpd server，和一個用來顯示資料的動態網頁。
* **Questions about the topic or our lab**  
  1. Yocto build system 是甚麼?     
  2. 動態網頁和一般的網頁有甚麼不同?

### Web framework like ruby on rails, django, etc.
* **Introduction**  
 網頁框架用於幫助或協助開發人員開發網站，或者從頭開發 Web 的應用程序。包括Web server，網絡資源和網絡的API(Application Programming Interface（應用程式介面）)。   
 ruby on rails : 是一種開發網頁的方法，所使用的語法是ruby，rails是ruby廣泛應用的一種，Rails平台上獨特的MVC開發架構，採取模型（Model）、外觀（View）、控制器（Controller）分離的開發方式，簡化了網頁開發的步驟。  
 Django : 提供給用 Python 來撰寫 Web 應用程式的一種網頁框架，提供一些建置網頁時常用的一些功能，如登入或是檔案上傳等等，使的網頁開發變簡單。   
HTML（HyperText Markup Language）主要是在瀏覽器中顯示一份文件的內容。HTML是由一些標記（tags）所構成，用來強調及組織一般性的文字，每個標記對瀏覽器下一個特定的指令，這些指令會告訴瀏覽器如何顯示文件的內容。  
* **Related parts of our lab**  
 建立程式介面，顯示Nitrogen6收集到的資訊，並且在板子與電腦之間傳遞訊息。   
* **Questions about the topic or our lab**  
 是不是需要先修網頁設計呢?   