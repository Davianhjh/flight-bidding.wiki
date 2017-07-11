**Passenger Module API reference:**

1.  **Method**   GET

    **Url**      

             /loginPassenger?username=...&password=...

    **Params**
  
             username:乘客登陆的用户名
             password:乘客登录的密码

    **Return**   
   
             username找不到 / username&password不匹配
             {
                 "result": -1
             }
             username&password匹配
             {
                 "result": 1,
                 "token": ...(Token),
                 "name": "Adam",
                 "phone": "13800008888"
             }

2.  **Method**   GET       
 
    **Url**      
             
             /flightInfo?lang=zh-cn(&flight=...)
       
    **Params**   

             lang: 语言（目前未用到）   
             flight: 乘客的航班号（可选）   
        
    **Return**   

             未指定航班号
             {       
                 "result": 1,
                 "flights": [
                     {
                         "flightno": "CZ6605",
                         "ticketno": "CZ6605WUHTOPEK000020H",
                         "date": "20170630",
                         "userstatus": 1,
                         "auctionID": "20170630CZ6605",
                         "auctionState": 1,
                         "departure": "Wuhan",
                         "departurecode": "WUH",
                         "arrival": "Beijing",
                         "arrivalcode": "PEK"
                     },
                     {
                         "flightno": "HU7187",
                         "ticketno": "HU7187PEKTOWUH000030H",
                         "date": "20170630",
                         "userstatus": -1,
                         "auctionID": "20170630HU7187",
                         "auctionState": -1,
                         "departure": "Beijing",
                         "departurecode": "PEK",
                         "arrival": "Wuhan",
                         "arrivalcode": "WUH"
                     }
                 ]
             }
             指定航班号
             {       
                 "result": 1,
                 "flights": [
                     {
                         "flightno": "CZ6605",
                         "ticketno": "CZ6605WUHTOPEK000020H",
                         "date": "20170630",
                         "userstatus": 1,
                         "auctionID": "20170630CZ6605",
                         "auctionState": 1,
                         "departure": "Wuhan",
                         "departurecode": "WUH",
                         "arrival": "Beijing",
                         "arrivalcode": "PEK"
                     }
                 ]
             }
             Token过期失效 / Token错误
             {       
                 "result": -1,
                 "flights": []
             }
             该乘客今天没有航班
             {       
                 "result": 1,
                 "flights": []
             }

3.  **Method**   GET

    **Url** 
   
             /bidding?action=...&flight=...&auctionid=...

    **Params**

             action: (status/agree) status查询用户同意状态和竞拍状态  agree确认用户同意参加竞拍
             flight: 乘客的航班号
             auctionid： 本次航班竞拍的id号（由上个接口传入）

    **Return**   

             status 竞拍的id号存在 & 乘客在那个航班上
             {
                 "result": 1,
                 "userstatus": 1,
                 "auctionState": 1,
                 "timetotal": 300,
                 "price": 512,
                 "type": 1
             }
             status 竞拍的id号不存在 / 乘客不在那个航班上
             {
                 "result": 1
                 "userstatus": 1,
                 "auctionState": -1,
                 "timetotal": -1,
                 "price": -1,
                 "type": -1
             }
             agree 竞拍的id号存在 & 乘客在那个航班上
             {
                 "result": 1,
                 "agree": -1
             }
             agree 竞拍的id号不存在 / 乘客不在那个航班上
             {
                 "result": 1,
                 "agree": 1
             }

4.  **Method**   GET

    **Url** 
             
             /biddingPrice?flight=...&auctionid=...&price=...

    **Params**

             flight: 乘客的航班号
             auctionid: 本次航班的竞拍号
             price: 乘客的出价

    **Return**  
  
             竞拍正在进行中 & 乘客同意参加竞拍
             {
                 "result": 1,
                 "bid": 1,
                 "price": "998"
             }
             竞拍id不存在 / 竞拍没有开始 / 竞拍已经结束
             {
                 "result": 1,
                 "bid": -1,
                 "price": -1
             }

5.  **Method**   GET

    **Url**      

             /timeRemaining?flight=...&auctionid=...

    **Params**   

             flight: 乘客的航班号
             auctionid: 本次航班的竞拍号

    **Return**   

             竞拍进行中
             {
                 "result": 1,
                 "totaltime": 300,
                 "timeleft": 281
             }
             竞拍已经结束
             {
                 "result": 1,
                 "totaltime": 300,
                 "timeleft": -1
             }
             竞拍还未开始 / 竞拍id不存在
             {
                 "result": 1,
                 "totaltime": -1,
                 "timeleft": -1
             }

6.   **Method**   GET

     **Url**      

              /biddingResult?flight=...&auctionid=...

     **Params**   

             flight: 乘客的航班号
             auctionid: 本次航班的竞拍号

     **Return**   

             没有中标
             {
                 "result": 1,
                 "rank": 7,
                 "seats": 5,
                 "hit": 0,
                 "price": 666,
                 "paid": false
             }
             中标了
             {
                 "result": 1,
                 "rank": 1,
                 "seats": 5,
                 "hit": 1,
                 "price": 999,
                 "paid": false
             }
             乘客没有参加竞拍 & 竞拍id存在
             {
                 "result": 1,
                 "rank": -1,
                 "seats": 5,
                 "hit": 0,
                 "price": -1,
             }
             竞拍id不存在
             {
                 "result": 1,
                 "rank": -1,
                 "seats": -1,
                 "hit": 0,
                 "price": -1
             }

7.  **Method**   GET

    **Url**     

             /heatLevel?flight=...&auctionid=...

    **Params**

             flight: 乘客的航班号
             auctionid: 本次航班的竞拍号

    **Return**  

             乘客竞拍当前的加价和热度
             {
                 result: 1,
                 max: 1000,
                 delta: 20,
                 heat: 3
             }

8.  **Method**   POST

    **Url**      

             /heatLevel?flight=...&auctionid=...

    **Params**

             delta: 乘客在之前出价的基础上的加价

    **Return**
             
             加价成功
             {
                 result: 1,
                 status: 1
             }
             加价失败
             {
                 result: 1,
                 status: -1
             }            

9.  **Method**    GET

    **Url** 
    
              /expChart?flight=...

    **Params**    
    
              flight: the flight number passenger is on boarding

    **Return**  
              
              the dictionary of the price of each probability ranging from 0% to 100% of bidding a seat
              {
                  "0": 217.73509660890267,
                  "1": 264.1767228826509,
                  "2": 310.61834915639906,
                  "3": 357.05997543014723,
                  "4": 403.5016017038955,
                  "5": 449.9432279776437,
                  "6": 459.9918643400607,
                  "7": 470.04050070247774,
                  "8": 480.0891370648948,
                  "9": 490.13777342731186,
                  "10": 500.1864097897289
              }

10. **Method**    POST

    **Url**

              /transaction?action=createBilling(confirmPayment)&flight=...&auctionid=...&method=alipay

    **Params**    
              
              action=createBilling  用户竞拍成功，为用户创建订单
              action=confirePayment  验证用户是否支付成功（body中加上支付宝返回的alipay_trade_app_pay_response json串）

    **Return**

              action=createBilling
              {
                  result: 1,
                  method: "Alipay",
                  status: false,
                  transactionID: ...,
                  signType: "RSA2",
                  signedstr: ...
              }
              action=confirmPayment 支付成功
              {
                  result: 1,
                  acknowledged: true
              }
              action=confirmPayment 支付失败
              {
                  result: 1,
                  acknowledged: false
              }


**Attendant Module API reference:**

1.  **Method**    GET
    
    **Url**

              /loginAttendant?username=...&password=...

    **Params**    
 
              username:空姐登陆的用户名
              password:空姐登录的密码            

    **Return**    
    
             username找不到 / username&password不匹配
             {
                 "result": -1
             }
             username&password匹配
             {
                 "result": 1,
                 "token": ...(Token),
                 "name": "Adel",
                 "phone": "1869999000"
             }

2.  **Method**   GET

    **Url**

             /attendantInfo

    **Return**

             空姐当天所有航班
             {
                 "result": 1,
                 "person": {
                     "name": "Adel",
                     "tel": "1869999000",
                     "imgurl": "http://example.img"
                 },
                 "flights": [
                     {
                         "flightno": "CZ6605",
                         "departure": "Wuhan",
                         "departurecode": "WUH",
                         "arrival": "Beijing",
                         "arrivalcode": "PEK",
                         "date": "20170630",
                         "auctionID": "20170630CZ6605",
                         "auctionState": "1",( 0: auction ended, 1: no auction exist, 2: auction is proceeding)
                         "seatnum": "-1",
                         "time": 300
                     }
                 ]
             }
             空姐当天没有航班
             {
                 "result": 1,
                 "person": {
                     "name": "Adel",
                     "tel": "1869999000",
                     "imgurl": "http://example.img"
                 },
                 "flights": []
             }
             Token失效 / Token错误
             {
                 "result": -1,
                 "person": {},
                 "flights": []
             }

3.  **Method**   POST

    **Url**

             /attendantInfo

    **Params** 
       
             flight: "CZ6605"  空姐的航班号

    **Return**

             空姐指定某个航班的信息
             {
                 "result": 1,
                 "person": {
                     "name": "Adel",
                     "tel": "1869999000",
                     "imgurl": "http://example.img"
                 },
                 "flights": [
                     {
                         "flightno": "CZ6605",
                         "departure": "Wuhan",
                         "departurecode": "WUH",
                         "arrival": "Beijing",
                         "arrivalcode": "PEK",
                         "date": "20170630",
                         "auctionID": "20170630CZ6605",
                         "auctionState": "1",( 0: auction ended, 1: no auction exist, 2: auction is proceeding)
                         "seatnum": "-1",
                         "time": 300
                     }
                 ]
             }


4.  **Method**   POST

    **Url**

             /startAuction

    **Params**

             flight: 空姐的航班号
             autionid: 本次航班的竞拍号
             seatnum: 设定竞拍的座位个数

    **Return**

             竞拍成功开启
             {
                 "result": 1,
                 "auction": 1,
                 "timelap": 300
             }
             竞拍重复（auctionid在竞拍参数表中已经存在）
             {
                 "result": 1,
                 "auction": -1,
                 "timelap": -1
             }
             Token失效 / Token错误
             {
                 "result": -1,
                 "auction": -1,
                 "timelap": -1
             }

5.  **Method**   POST

    **Url**

             /biddingResult

    **Params**

             flight: 空姐的航班号
             autionid: 本次航班的竞拍号

    **Return**

             空姐收到的竞拍结果
             {
                 "result": 1,
                 "timestamp": 1498804762000,
                 "flight": "CZ6605",
                 "person": [
                     {
                         "name": "Grutta",
                         "tel": "13800068888",
                         "seat": "26N",
                         "price": 999,
                         "paid": true
                     },
                     {
                         "name": "Ella",
                         "tel": "13800048888",
                         "seat": "24L",
                         "price": 998,
                         "paid": false
                     },
                     {
                         "name": "Frady",
                         "tel": "13800058888",
                         "seat": "25M",
                         "price": 864,
                         "paid": false
                     },
                     {
                         "name": "Ben",
                         "tel": "13800018888",
                         "seat": "21I",
                         "price": 834,
                         "paid": false
                     }
                 ]
             }
             竞拍id不存在
             {
                 "result": 1,
                 "timestamp": -1,
                 "flight": -1,
                 "person": []
             }
             Token失效 / Token错误
             {
                 "result": -1,
                 "timestamp": -1,
                 "flight": -1,
                 "person": []
             }

6.  **Method**   POST

    **Url**

             /setPaid

    **Params**

             flight: 空姐的航班号
             autionid: 本次航班的竞拍号
             name: 付款人姓名

    **Return**

             设置成功 & 修改成功
             {
                 "result": 1,
                 "paid": true
             }
             竞拍id不存在 / 该人不在此航班上
             {
                 "result": 1,
                 "paid": false
             }
             Token失效 / Token错误
              {
                 "result": -1,
                 "paid": false
             }