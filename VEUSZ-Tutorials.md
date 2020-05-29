This page provides tutorials on doing basic tasks in VEUSZ.

## How to import multiple data files in VEUSZ?
The procedure for importing multiple data files in VEUSZ is same as that for a single file. However, VEUSZ requires the column-headers to be unique. It means that these data files should not contain data with same column-headers. For example,
if you first import 'June.txt' and then 'July.txt', the data of first will be replaced by the latter file.

```
#June.txt
day temperature
1 25
2 27
3 26
```

```
#July.txt
day  temperature
1 29
2 28
3 30
```

To avoid this issue, VEUSZ provides an option of add a prefix or suffix in the name coulom-headers in the data import dialogue box. For instance, while importing the above mentioned two files, you can add suffix '_June' and '_July' to the first and second file, respectively. It will change the coulomn headers of first file to 'day_June' and 'temperature_June' and that of second file to 'day_July' and 'temperature_July'.



## How to create Histograms in VEUSZ?

## How to write a basic script to process multiple files with VEUSZ?

## How to edit/modify existing data set?

## How to create new data using editing data?