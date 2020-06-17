# Day2

1. wiki & quiz 
2. Hopkins Covid [data](https://github.com/CSSEGISandData/COVID-19/tree/master/csse_covid_19_data/csse_covid_19_daily_report)
3. csv: comma separated values 
4. JSON: javascript object notation
5. copy Q data into test.csv, save to covid19 
6. New Python file: csv2json.py
7. fileObj = open("test.csv", "r") *r, w, or a are the options
   datalist = fileObj.readlines()
   fileObj.close() 
8. conflist = [] # creat empty list cons
   for country in datalist: #fill list with data in json formate
      #print(country)
      templist = country.split(",") #loop though and split data into templist 
      pname = templist[2] #extract each variable with index
      cname = templist[3]
      lat = templist[5]
      lon = templist[6]
      conf = int(templist[7]) 
      #print(pname + cname + lat + lon + conf) 
      conflist.append({"pname":pname,"cname":cname,"lat":lat,"lon":lon,"conf":conf} #add objects to conf
)
9. #print(conflist)
   conflist.sort(key=lambda s: s['conf'], reverse=True) #sort list using confirmed number 
   fileout = open("test.js","w") 
   fileout.write("data = " + str(conflist))
   fileout.close()

10. same thing with real data (06.15.2020)
11. teacher's code: https://github.com/mdjhoel/summercovid/blob/master/dashboard/js/readtest.py 