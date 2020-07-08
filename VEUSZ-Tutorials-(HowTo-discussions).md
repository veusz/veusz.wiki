This page provides tutorials on doing basic tasks in VEUSZ. 

You are welcome to contribute to further improve the contents of this page. 
* If you know a better/another method to perform these tasks, feel free to add it below the already explained method. You may give them headings as 'Method-1' and 'Method-2'.
* You can also improve the existing answer by adding your comments at the end of these answers. 
* You can also add your own questions and answer them. 


## How to import multiple data files in VEUSZ?
The procedure for importing multiple data files in VEUSZ is same as that for a single file. However, VEUSZ requires the column-headers to be unique. It means that these data files should not contain data with same column-headers. For example,
if you first import 'June.txt' and then 'July.txt', the data of first file will be replaced by the latter file.

```
#June.txt
day temperature
1 25
2 27
3 26
4 25
5 24
```

```
#July.txt
day  temperature
1 29
2 28
3 30
4 28
5 27
```

To avoid this issue, VEUSZ provides an option of add a prefix or suffix in the name of the coulom-headers in the data import dialogue box. For instance, while importing the above mentioned two files, you can add suffix '_June' and '_July' to the first and second file, respectively. It will change the coulomn headers of first file to 'day_June' and 'temperature_June' and that of second file to 'day_July' and 'temperature_July'. You can then find and select these modified name of column headers in properties-window of widgets to plot your desired data. 


## How to write a basic script to process multiple files in batch mode?
If you import a second file with same column headers as that of first one, it will replace the data of first file and VEUSZ will immediately show the updated plot for the data of second file. This fact can be used to process multiple files in batch mode. 
Example: Suppose you have 3 files with the name as 'temp_300_degree.profile', 'temp_400_degree.profile', and 'temp_500_degree.profile', and you wish to generate an X-Y graph using column-1 and column-2 of these files. It can be  achieved in an automated way by following steps:

**STEP-1:** Import one of these files and create the graph in your desired fashion.
 
**STEP-2:** Save the .vsz file.

**STEP-3:** Create a new 'autoplot-script.py' file using any text editor in the same location where your .vsz file is placed. Copy-paste following lines in this file.
```
import os
current_dir=os.getcwd()
collection = [300, 400, 500]

AddImportPath('%s' % current_dir)  
ExportPath = '%s' % current_dir

#range([start], stop[, step])
#for x in range (300, 600, 100):
for x in collection:
    filename='temp_%s_degree' % x
    ImportFileCSV('%s.profile' % filename, delimiter = ' ', readrows=False, dsprefix='', dssuffix='', linked=True, encoding='utf_8', renames={})
    Export('%s/%s.png' % (ExportPath, filename), color=True, page=0, dpi=100, antialias=True, quality=85, backcolor='#ffffff00', pdfdpi=150, svgtextastext=False)
```
**STEP-5:** Import this above 'autoplot-script.py' file by executing following command. (If the console window is not showing, you can open it from the menu bar (Menu bar --> View --> Windows --> Console window). 
```
exec(open("./autoplot-script.py").read())
```

It will save the X-Y plot for all the three files in png format in the folder where the .vsz file is saved.

**ANOTHER EXAMPLE:**

VEUSZ has very robust scripting capabilities and you can perform very complex tasks using such scripts. Here is one more example, where you wish to plot an XY plot of data of the same above-mentioned file, then fit it in a linear curve (a+b*x). You have created one such plot for one data file and you wish to process several other data files in batch mode. It is also desired to output values of fitting parameter 'a' and 'b' in a text file, fir_parameter.txt. The following script does the above task.
```
import os
current_dir=os.getcwd()

collection = [300, 400, 500]

AddImportPath('%s' % current_dir)
ExportPath = '%s' % current_dir

f= open("fit_parameters.txt","w+")
f.write("a b \n")

#range([start], stop[, step])
#for x in range (200, 900, 100):
for x in collection:
    filename='temp_%s_degree' % x
    ImportFileCSV('%s.profile' % filename, delimiter = ' ', readrows=False, dsprefix='', dssuffix='', linked=True, encoding='utf_8', renames={})

    #Name of base page, graph, and fit widget is page1, graph1, and fit1, respectively. 
    graph = Root.page1.graph1        
    graph.fit1.Action('fit')  #Equivalent to clicking on 'Fit Function' button given in 'Properties' of fit widget.
    fit_parameters = graph.fit1.values.val
    print(fit_parameters)
    a1 = fit_parameters["a"]
    b1 = fit_parameters["b"]     
    
    f.write("%s %f %f \n" % (x, c1, c2))
    Export('%s/images/%s.png' % (ExportPath, filename), color=True, page=0, dpi=100, antialias=True, quality=85, backcolor='#ffffff00', pdfdpi=150, svgtextastext=False)

f.close()
``` 
For more details on using VEUSZ from the command line, see https://veusz.github.io/docs/manual/api.html 

## How to create new data?
 You can create new data using **Create dataset** wizard. To open this wizard, navigate to menu bar and then choose **Data --> Create..** . 
Here there are two sections- (1) Method of creating dataset (2) Dataset values or expressions. The first section lets you choose one of three methods to create a dataset. In the second section you provide required details to create this dataset. These three methods are described below:

### 1. Value or range:
You can use this method to create a dataset with a constant value or range of natural numbers.

**Example 1 (Constant value)**: To create a dataset with a name "New_Data" such as New_Data = {1,1,1,1,1,1,1,1,1,1}, fill the following value in the given boxes and then click on 'Create' button.
Name = New_Data  
Number of steps =10
Value = 1

**Example 2 (Range of natural numbers)**: To create a dataset with a name "New_Data" such as New_Data = {1,2,3,4,5,6,7,8,9,10}, fill following value in the given boxes, and then click on 'Create' button.
Name = New_Data  
Number of steps =10
Value = 1:10

### 2. Parametric (as an expression of t):
Use this method to create a data using an expression in 't'. Terms are self-explanatory. For example, if t = `0` to `5` in `10` steps is used then VEUSZ will evaluate t at the interval of ((5-0)/10)) = 0.5, starting from 0.5 till 5, i.e., at {0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5}. Note that the function will not be evaluated at the lower bound. Enter your expression in 'Value' box. Expressions are in Python NumPy syntax and can include the usual mathematical functions, e.g., sin(t), exp(t), log(t) etc. 
Example: The following dataset will be generated if 't = 0 to 5 in 10 steps' is used with 'Value = t**2' : {0.25, 1, 2.25, 4, 6.25, 9, 12.25, 16, 20.25, 25}.

### 3. Expression using existing dataset:
As the title suggests, use this method to create data using existing data. For example, you have a dataset 'X_data' and you wish to create a new data 'X_data_2' such as X_data_2 = X_data*X_data. To achieve this, enter `X_data*X_data` in 'Value'. 


## How to create Histograms in VEUSZ?

## How to edit/modify existing data set?
 
 