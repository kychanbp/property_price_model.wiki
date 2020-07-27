# Base Url
* https://hkapi.centanet.com/api

# Transaction/Map.json
Return a list of transactions

* `order`(str) : `desc`, `asc`
* `sort`(str) : `score`,`reg_date`,`price`,`n_size`,`size`,`n_unit`,`unit`
* `daterange`(int:90<=x<=180) : past x days' records. 
* `refdate`(YYYYMMDD) : the date of which past x days started to count.
* `pagesize`(int) : the number of records returned per query.

## Dictionary
* `score` : 綜合排名
* `reg_date` : 成交日期
* `price` : 成交價格
* `n_size` : 實用面積
* `size` : 建築面積
* `n_unit` : 實用尺價
* `unit`: 建築尺價

## Sample Query
```
curl --location --request POST 'https://hkapi.centanet.com/api/Transaction/Map.json' \
--header 'userId: ff0a1e7e-73fa-459b-bc0d-f5acd0ba228c' \
--header 'lang: tc' \
--header 'Content-Type: application/json; charset=UTF-8' \
--header 'Connection: Keep-Alive' \
--header 'User-Agent: okhttp/4.7.2' \
--data-raw '{"daterange":180,"postType":"s","refdate":"20200701","order":"desc","page":1,"pageSize":20,"pixelHeight":2220,"pixelWidth":1080,"points[0].lat":22.695053063373795,"points[0].lng":113.85844465345144,"points[1].lat":22.695053063373795,"points[1].lng":114.38281349837781,"points[2].lat":21.993328259196705,"points[2].lng":114.38281349837781,"points[3].lat":21.993328259196705,"points[3].lng":113.85844465345144,"sort":"score","zoom":9.745128631591797,"platform":"android"}'
```
## Sameple Return
```"AItems": [
        {
            "TransactionID": "20200701-AC-GM60002020060008",
            "IsRelated": true,
            "RegDateString": "01/07/2020",
            "CblgCode": "DJRDQRSVRQ",
            "CestCode": null,
            "Data_Source": "A",
            "Memorial": "GM60002020060008",
            "RegDate": "2020-07-01T00:00:00",
            "InsDate": "0001-01-01T00:00:00",
            "PostType": "S",
            "Price": 7650000.0,
            "Rental": 0.0,
            "RFT_NArea": 434,
            "RFT_UPrice": 17627,
            "INT_GArea": 603,
            "INT_UPrice": 12687,
            "CX": "E室",
            "CY": "高層",
            "c_estate": "新寶城",
            "c_phase": "",
            "c_property": "1座",
            "scp_c": "將軍澳",
            "scp_mkt": "KL",
            "pc_addr": "銀澳路1號",
            "PropertyInfo": {
                "Est_Type": "normal",
                "BldgAge": 21,
                "SchoolNet": null,
                "SitePlanList": null,
                "FloorPlanList": null
            },
            "ThumbnailPath": "http://hkis.centanet.com/p/4lRHHB1j7cumTrUMB1DVGJDm5WLm2uOy.jpg",
            "MediaCount": 4,
            "UnRead": false
        },]
```

# Transaction/Detail.json
Return transaction details for a particular transaction

* `data_source`(lowecase str) : see `Transaction/Map.json` response
* `id` : `TransactionID` from `Transaction/Map.json` response

## Sample Query
```
curl --location --request POST 'https://hkapi.centanet.com/api/Transaction/Detail.json' \
--header 'userId: ff0a1e7e-73fa-459b-bc0d-f5acd0ba228c' \
--header 'lang: tc' \
--header 'Content-Type: application/json; charset=UTF-8' \
--header 'Connection: Keep-Alive' \
--header 'User-Agent: okhttp/4.7.2' \
--data-raw '{"data_source":"a","id":"20200724-AC-OTR0002020070001","platform":"android"}'
```

## Sample Response
```
{
    "Transaction": {
        "ID": "20200724-AC-OTR0002020070001",
        "Bigestcode": "DEPPWPPSPE",
        "Cestcode": "DEPPWPPSEE",
        "Cblgcode": "DEEPWBPEPE",
        "ThumbnailUrl": "http://hkis.centanet.com/p/2B/17/34F2313346FEA754623F808AA9B4-1.jpg",
        "Consider": 9480000.0,
        "Elocation1": "B",
        "X_Axis": "",
        "Y_Axis": "Upper Floor",
        "CX_Axis": "",
        "CY_Axis": "高層",
        "Rft_NArea": 842,
        "Rft_UPrice": 11259,
        "Int_Garea": 0,
        "Int_Uprice": 0,
        "Memorial": "OTR0002020070001",
        "Reg_Date": "08/07/2020",
        "Ins_Date": "24/07/2020",
        "Int_BlgAge": 5,
        "RegAddr": "",
        "Data_Source": "A",
        "PostType": "S",
        "NameTC": "嵐山 2期 1座 高層"
    },
    "PropertyInfo": {
        "scp_c": "大埔半山/康樂園",
        "scp_e": "Tai Po Mid Level/Hong Lok Yuen",
        "c_estate": "嵐山",
        "e_estate": "Mont Vert",
        "c_phase": "2期",
        "e_phase": "PHASE 2",
        "c_property": "1座",
        "e_property": "Tower 1",
        "pc_addr": "鳳園路9號",
        "pe_addr": "9 Fung Yuen Road",
        "Est_Type": "phase"
    },
    "EstatePhotoUrl": "http://hkis.centanet.com/p/tEWyFcHI8Pv0HacZJ-TF-qy3tmS2ZLTk.jpg",
    "Share": {
        "Url": null,
        "Title": null,
        "Body": null,
        "Desc01": null,
        "Desc02": null
    },
    "HMA": {
        "type": 2,
        "code": "DEPPWPPSEE",
        "est_type": "phase ",
        "dbcode": "P",
        "dbc": "大埔區",
        "dbe": "Tai Po District",
        "bldggpid": null,
        "bldggp_c": null,
        "bldggp_e": null,
        "url": null,
        "hma_id": "HMA185",
        "HMA_Lng": 114.175596,
        "HMA_Lat": 22.458973,
        "hma_c": "大埔市中心",
        "hma_e": "Tai Po Town Centre  "
    }
}
```