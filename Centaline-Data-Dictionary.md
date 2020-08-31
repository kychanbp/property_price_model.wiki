# Transactional Items
| Item          | Description                              |
|---------------|------------------------------------------|
| TransactionID | Unique ID                                |
| IsRelated     | Unknown                                  |
| RegDateString | Registration Data in DD/MM/YYY format    |
| CblgCode      | Block Code                               |
| CestCode      | Estate Code                              |
| Data_Source   | Unknown                                  |
| Memorial      | Unknown                                  |
| RegDate       | Registration Date in YYYY-MM-DD HH:MM:SS |
| InsDate       | Unknown                                  |
| PostType      | S                                        |
| Price         | Price                                    |
| Rental        | 0                                        |
| RFT_NArea     | 實用面積　（尺）                         |
| RFT_UPrice    | 實用尺價                                 |
| INT_GArea     | 建築面積（尺）                           |
| INT_UPrice    | 建築尺價                                 |
| CX            | Room Number                              |
| CY            | Level (High, Mid, Low)                   |
| c_estate      | Chinese Estate Name                      |
| c_phase       | Chinese Phase Name                       |
| c_property    | Chinese Block Name                       |
| scp_c         | Chinese Districts                        |
| scp_mkt       | Chinese Region (HK, KLN, etc)            |
| pc_addr       | Street Address                           |

# Transaction Detail
| Item         | Description                                                     |
|--------------|-----------------------------------------------------------------|
| ID           | transaction id                                                  |
| Bigestcode   | unknown                                                         |
| Cestcode     | estate code                                                     |
| Cblgcode     | block cod                                                       |
| ThumbnailUrl | url                                                             |
| Consider     | price                                                           |
| Elocation1   | unknown                                                         |
| X_Axis       | eng room number                                                 |
| Y_Axis       | eng level                                                       |
| CX_Axis      | room number                                                     |
| CY_Axis      | level                                                           |
| Rft_NArea    | same as transaction item                                        |
| Rft_UPrice   | same as transaction item                                        |
| Int_Garea    | same as transaction item                                        |
| Int_Uprice   | same as transaction iutem                                       |
| Memorial     | Unknown                                                         |
| Reg_Date     | not equal to Ins_Date                                           |
| Ins_Date     | Reg Date in Transaction Item                                    |
| Int_BlgAge   | Age of the building                                             |
| RegAddr      | unknown                                                         |
| Data_Source  | Unknown                                                         |
| PostType     | S                                                               |
| NameTC       | the name describing the property: estate, property, level, room |
| scp_c        | chinese district name                                           |
| scp_e        | english district name                                           |
| c_estate     | chinese estate name                                             |
| e_estate     | english estate name                                             |
| c_phase      | chinese phase                                                   |
| e_phase      | english phase                                                   |
| c_property   | chinese block name                                              |
| e_property   | english block name                                              |
| pc_addr      | chinese address                                                 |
| pe_addr      | english address                                                 |
| Est_Type     | type of the estate (single, etc)                                |
| HMA_type     | unknown                                                         |
| code         | unknown                                                         |
| est_type     | type of the estate (single, etc)                                |
| dbcode       | code of district                                                |
| dbc          | district (chinese)                                              |
| dbe          | district (english)                                              |
| bldggpid     | null                                                            |
| bldggp_c     | null                                                            |
| bldggp_e     | null                                                            |
| url          | null                                                            |
| hma_id       | id of the region (the region is smaller than 18 districts)      |
| HMA_Lng      | longtitude (114.)                                               |
| HMA_Lat      | latitide (22.)                                                  |
| hma_c        | region (chinese)                                                |
| hma_e        | region (english)                                                |

# Building Information
| Item          | Description                                            |
|---------------|--------------------------------------------------------|
| intcestcode   | cestcode                                               |
| bigest        | null                                                   |
| bigestcode    | null                                                   |
| centaest      | unknown (some kind of code)                            |
| cestcode      | chinese estate code                                    |
| centabldg     | unknown (some kind of code)                            |
| cblgcode      | chinese block code                                     |
| ThumbnailPath | url                                                    |
| geo_refno     | unknown (some kind of code)                            |
| bpolycode     | unknown (some kind of code)                            |
| usage         | usage of the building (RH,etc)                         |
| e_estate      | same as before                                         |
| e_phase       | same as before                                         |
| e_property    | same as before                                         |
| pe_blgnm1     | address down to block level                            |
| pe_blgnm2     | address down to buildling level                        |
| pe_addr       | address down to street level                           |
| c_estate      | same as before                                         |
| c_phase       | same as before                                         |
| c_property    | same as before                                         |
| pc_blgnm1     | chinese version of pe_blgnm1                           |
| pc_blgnm2     | chinese version of pe_blgnm2                           |
| pc_sbnm       | chinese version of pe_blgnm2 (slightly different only) |
| pc_addr       | chinese version of pe_addr                             |
| opdate        | 入伙日期                                               |
| blg_age       | age of the block                                       |
| unit_cnt      | 單位數目                                               |
| x_cnt         | 每層伙數                                               |
| y_cnt         | 層數                                                   |
| tpu           | unknown                                                |
| centadist     | district code                                          |
| c_dist        | chinese district                                       |
| e_dist        | english district                                       |
| clu_ccode     | subdistrict code                                       |
| scp_id        | district code                                          |
| scp_c         | chinese district                                       |
| scp_e         | english district                                       |
| scp_mkt       | unknown                                                |
| scp_cpa       | unknown                                                |
| scp_rica      | unknown                                                |
| pc_street     | chinese street name                                    |
| pe_street     | english street name                                    |
| pc_stno       | street no                                              |
| pe_stno       | street no                                              |
| lux_final     | unknown (luxury?)                                      |
| lpt_x         | Hong Kong Coodinate                                    |
| lpt_y         | Hong Kong Coordaite                                    |
| Lng           | Lng                                                    |
| Lat           | Lat                                                    |
| x_axis        | unknown                                                |
| x_axis2       | unknown                                                |
| y_axis        | unknown                                                |
| y_axis2       | unknown                                                |
| ppt_rank      | unknown                                                |
| est_type      | type of estate (normal,etc)                            |