# Day2

1. wiki & quiz 
2. Hopkins Covid [data](https://github.com/CSSEGISandData/COVID-19/tree/master/csse_covid_19_data/csse_covid_19_daily_report)
3. csv: comma separated values 
4. JSOM: javascript object notation
5. copy Q data into test.csv, save to covid19 
6. New Python file: csv2json.py
7. fileObj = open("test.csv", "r") *r, w, or a are the options
   datalist = fileObj.readlines()
   fileObj.close() 
open csv.test, move it in list, close file 
create empty list conf
fill list with data in json formate
loop though and split data into templist 
extract each variable, index  
add objects to conflict  
sort list using confirmed number 
new file test.js


same thing with real thing
8. for loop 

fileObj = open("06-15-2020.csv", "r") # r, w, or a are the options
fileObj.readline()
datalist = fileObj.readlines()
fileObj.close()
#print(datalist)

conflist = []
for country in datalist:
    #print(country)
    templist = country.split(",")
    pname = templist[2]
    cname = templist[3]
    lat = templist[5]
    lon = templist[6]
    conf = int(templist[7])
    #print(pname + cname + lat + lon + conf)
    conflist.append({"pname":pname,"cname":cname,"lat":lat,"lon":lon,"conf":conf}
)
#print(conflist)
conflist.sort(key=lambda s: s['conf'], reverse=True)
fileout = open("06-15-2020.js","w")
fileout.write("data = " + str(conflist))
fileout.close()


https://github.com/mdjhoel/summercovid/blob/master/dashboard/js/readtest.py 