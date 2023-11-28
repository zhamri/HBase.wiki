```
/Users/zhamri/Downloads/emp_data.csv

hbase org.apache.hadoop.hbase.mapreduce.ImportTsv -Dimporttsv.separator=’,’ -Dimporttsv.columns=’HBASE_ROW_KEY,cf:ename,cf:designation,cf:manager,cf:hire_date,cf:sal,cf:deptno’ emp_data /Users/zhamri/Downloads/emp_data.csv

hbase org.apache.hadoop.hbase.mapreduce.ImportTsv \
    -Dimporttsv.separator=',' \
    -Dimporttsv.columns='HBASE_ROW_KEY,cf:name,cf:designation,cf:manager,cf:hire_date,cf:sal,cf:deptno' \
    emp_data \
    /Users/zhamri/Downloads/emp_data.csv
```

```
hbase org.apache.hadoop.hbase.mapreduce.ImportTsv -Dimporttsv.separator=”,” -Dimporttsv.columns=HBASE_ROW_KEY,cf emp_data /Users/zhamri/Downloads/emp_data.csv
```