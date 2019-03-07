* import json
* from datetime import datetime, timedelta
* import datetime

* getdata = open('data.json').read()
* data1 = json.loads(getdata)
* #print (data1)

* Ndays=input("Input no. of days: ")
* print (Ndays)

* datearray = []
* list1 = []
* for d in data1:
*   datearray.append(d['creationTimestamp'])
* print (datearray)

* date1 = datetime.date.today()

* #print (date1)

* print(datetime.datetime.today())
* #print(timedelta(days=N))
* print(Ndays)
* calculated_date = (datetime.datetime.today() - timedelta(days=int(Ndays))).isoformat()

* print(calculated_date)
* #print (calculated_date > datearray[2])
* #print (calculated_date < datearray[2])

* for d in data1:
*   if (d['creationTimestamp'] >= calculated_date):
*     list1.append(d)

* print (list1)  
