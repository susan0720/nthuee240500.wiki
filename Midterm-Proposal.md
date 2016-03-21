# **自動繪製平面地圖**    
## Objective   
 * 期中 : 在網頁上做出地圖，用三軸加速器控制地圖裡的虛擬車子移動。並且加入地形高度資料。   
 * 期末 : 用Nitrogen6X控制自走車，搭配其上的距離感測，紀錄繪製地圖顯示在網頁上。   

## List of software or hardware components   
 * hardware   
1. 移動 (movement)：server motor with encoder (可以移動特定距離)    
2. 通訊 (communication)：XBEE   
3. 感測 (sensors)：Ultrasound distance, infrared, touch wire, brightness, compass, 2D accelerometers; 超音波 紅外線 蟑螂腳 光敏電阻(亮度) 羅盤 二軸加速度感測器   
4. 發出聲音：Speaker 蜂鳴器   
5. 顯示：七段顯示器 LED   
6. Nitrogen6x   
   感測 (sensors)：accelerometers, camera, touch screen; 三軸加速計 攝影機 觸控螢幕   
 * software      
1. HTML : 製作網頁。   
2. C/python code : 接收感測資料並計算。   
3. javascript : 顯示在網頁上。   

## Schematic or flow diagram of your system     
用Nitrogen6x控制自走車，會自行判斷障礙物(利用超音波)並繞過去，把空間內的可行經路徑及相對應的等高線顯示在網頁上，製成地圖。