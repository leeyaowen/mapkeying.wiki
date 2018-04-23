1.至postgresql官網下載資料庫軟體  
[請下載9.5版](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)  
[請下載pgAdmin 3](https://www.pgadmin.org/download/)  
2.伺服器選擇預設  
3.密碼輸入2717484  
4.建立一資料庫名為forest  
![](http://i.imgur.com/9mG2DEo.jpg)  
5.建立一關連表名，此設置為plotdata  
![](http://i.imgur.com/4HXRFfC.jpg)  
6.設定欄位屬性，包含x1,y1,x2,y2,tag,sp,dbh,x3,y3共9個欄位，除dbh設定為numeric，其餘皆為text  
![](http://i.imgur.com/p7VDJiy.jpg)  
7.至constraints設定tag為primary key  
![](http://i.imgur.com/027kGcc.jpg)  
8.匯入資料(使用csv檔須先轉為UTF-8編碼)(將csv檔以記事本開啟另存新檔，編碼改為UTF-8，直接存檔)  
![](http://i.imgur.com/Aghu3Ef.jpg)