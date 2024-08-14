# 什麼是流量追蹤?為什麼要做?
我們經常在傳單或其他宣傳品上放上 QR code，以方便使用者來連結到我們的網站、粉專等，  
這時便可以透過追蹤，來得知有多少人曾經掃過這個 QR code，  
這樣方便我們知道本次的宣傳成效如何，以改善未來每一次的宣傳活動
# 追蹤是怎麼做到的?(原理解說)
以 Google 為例，當我們連到 Google 的網頁時，我們可以這樣理解(不含追蹤的情況)  
`手機➔google.com`  
這時只有 Google 會知道它被多少人連線，但我們想知道  
**有多少人透過"我們的" QRcode 連到 Google**  
因此應該要變成...  
`手機➔追蹤連結➔google.com`  
這時追蹤連結就會記錄下有多少人"路過"這條路線，所以我們只要將追蹤連結製作成 QRcode，  
自然就能得到數據了

# 那具體要怎麼做呢...?
## 步驟1. 產生追蹤連結  
新手推薦使用 [bitly](https://bitly.com/) 這套工具，它原本的用途是當原連結過長時，將網址縮短用的**短網址服務**，但同時可以產生簡單的報表，記錄下有多少人連過你的網址

1. 首先，前往 [bitly](https://bitly.com/) 的首頁，點選右上方的`Log in`  
![bitly_home_page](https://user-images.githubusercontent.com/10682789/170877973-56144161-c232-47b8-b583-fe0361d77402.png)
2. 使用自己習慣的登入方式，如果尚未申辦帳號，請依照流程先行註冊
> 如果手上持有google隊帳的，請用 Google 登入並選擇隊帳，即可不用註冊
3. 來到主控板後，直接點擊右上方橘色的`CREATE`  
![bitly_dashboard](https://user-images.githubusercontent.com/10682789/170878710-9d51aa48-3049-4853-8ef3-6b3f05ee8b44.png)
4. 在右側的`ENTER LONG URL`中填入你的目標網址，按下下方橘色的`CREATE`  
![CREATE_URL](https://user-images.githubusercontent.com/10682789/170878834-3072c8d6-35d6-4802-b77d-61703cfd7dab.png)
5. 請記得修改`TITLE`至你本次活動的名稱如`111招生QR`等，並於修改後按下鍵盤`ENTER`存檔  
(也可以在下方的`Tags`輸入標籤方便分類，或者在`CUSTOMIZE BACK-HALF`中自訂你的追蹤網址)  
就可以按下`Copy`複製連結  
![URL_CREATED](https://user-images.githubusercontent.com/10682789/170879083-dd452fe2-c8bf-4bdd-859c-f043c4306458.png)
6. 完成！你接著就可以在左邊看到曾經連線過的人數囉，點擊後也可以在中間看到更多統計數據  
![image](https://user-images.githubusercontent.com/10682789/170879219-167a8033-92c5-489c-9689-c9e305c48617.png)

## 步驟2. 產生 QR code
這裡推薦使用 [這個](https://qr.ioi.tw/zh/) QR 碼產生器  
在左側貼上剛剛產生的網址，在右邊設定顏色、圓角、QR 去背、LOGO 等  
就可以`下載 QR 碼`或者是對圖片右鍵`複製圖片`就完成囉！

**注意事項！**
1. 不適當修改容錯率及密度，都可能導致 QR 碼失效
2. LOGO 請勿過大，否則也可能造成 QR 碼失效
3. 可以先將`QR 碼尺寸`拉大，貼入編輯軟體中再縮小，有效防止畫質降低
4. QR 碼製作完成**請先使用手機先掃一遍**，由於 iPhone 解析 QR 能力較佳，**請勿只使用 iPhone 測試**
(遇過太多 iPhone 掃得出來，其他手機掃不出來的案例)  
![QR_sample](https://user-images.githubusercontent.com/10682789/170880088-36ac1de4-eab9-42ac-accb-7416d1b6f4cc.png)