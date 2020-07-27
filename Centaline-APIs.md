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