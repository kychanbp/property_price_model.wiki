# api/Transaction/Map.json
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
        },]```