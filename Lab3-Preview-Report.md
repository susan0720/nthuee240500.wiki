# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains
* CMake 

### Cross-compiler tool chains
* **Introduction**  
 tool chain 是指在開發過程中所需要用到的工具，包括Binutils、C library、compiler和debugger(常用GNU Debugger)。一般compiler是在所要執行軟體的CPU上編譯，但是像ARM這種嵌入式系統，無法支援編譯器的大量運算及資源，因此，我們需要較小型的函式庫，如uClibc或eglibc；運算方面，在PC上先編譯好再給ARM使用會更加快速，此種編譯好程式後，使用在不同平台的編譯器，且含有較小型的函式庫，就叫做Cross-compiler。
* **Related parts of our lab**  
 安裝GCC，把lab1寫好的helloworld.c複製過來，用Cross-compiler產生可執行檔helloworld_arm，用kermit登入板子，執行後印出"您好，世界"。
* **Questions about the topic or our lab**  
  hardware floating point accelerator是甚麼?作用是甚麼?   

### CMake
* **Introduction**  
假設執行檔包含很多原始碼，每一次重新編譯都需要很多步驟，為了讓程式編譯更有效率，使用make來找目錄下的makefile文字檔，裡面記載如何編譯原始碼的詳細資訊，make會判別是否有更改過內容並自動執行更新檔，因此只會重新編譯部分原始碼，缺點是makefile必須要自己寫，不過，CMake是個跨平台的makefile產生器，會自動產生專案的makefile，適合入門。 
* **Related parts of our lab**  
 下載opencv的範例，然後make，看最後顯示的圖像。  
* **Questions about the topic or our lab**  
 因為輸入的指令和沒有裝CMake但寫好makefile時好像差不多，所以是只要裝好，他就會自動產生相關的makefile嗎? 




