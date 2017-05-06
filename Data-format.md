Sensor sends two types of data via UDP protocol:

**Metadata** which describe proper data and are being used to inform Monitor about new resources. They are begin send before sending proper data, after that they are transmitted periodically in configurable intervals, in case that the first 
package has been lost.

Example json:
```json
{  
   "dataType":"Metadata",
   "resourceID":"030B4A85-1B7C-11CF-9D53-00AA003C9CB6",
   "name":"MSI Laptop",
   "description":"PC (MSI, intel i5...)",
   "measuresArray":[  
      {  
         "measureType":"MemoryUsage",
         "unit":"Megabytes",
         "measureID":"030B4A82-1B7C-11CF-9D53-00AA003C9CB6",
         "maxValue":"16384"
      },
      {  
         "measureType":"CpuUsage",
         "unit":"Percentage",
         "measureID":"030B4A82-1B7C-11CF-9D53-00AA003C9CB5",
         "maxValue":"100"
      }
   ]
}
```

Corresponding data example json:
```json
{  
   "dataType":"Data",
   "resourceID":"030B4A85-1B7C-11CF-9D53-00AA003C9CB6",
   "timestamp":"2017-04-29T18:46:19Z",
   "measuresArray":[  
      {  
         "measureID":"030B4A82-1B7C-11CF-9D53-00AA003C9CB6",
         "value":"7543"
      },
      {  
         "measureID":"030B4A82-1B7C-11CF-9D53-00AA003C9CB5",
         "value":"12"
      }
   ]
}
```