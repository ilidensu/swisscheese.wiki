> Component 2: 
> Global record &recout; 

> Instantiate &recout (&recout = GetLevel0()(1).GetRecord(record.[Record Name]) or &recout = CreateRecord(record.[RecordName]) or however you wish to instantiate it). 

> Component 1 
> Global Record &recout; 
> Local Record &rec; 
> Instaniate &rec. 

> &rec.emplid.value = &recout.emplid1.value; 
> &rec.age.value = &recout.age1.value; 
> &recout.location.value = &recout.location1.value.