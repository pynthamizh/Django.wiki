use this line 
```
Farmer.objects.last().id //Farmer = model name
```

if you want to get last inserted object 
```
Farmer.objects.last()
```
OR
```
obj = modelname(name="yourname")
obj.save()
obj.id // it will return your stored objet id
```