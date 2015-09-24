**Does an output slice have a separate underlying array to the input slice, to avoid any memory management issues?**

Yes, the output slice has a separate underlying array to the input slice. Input slices, or maps, are not modified by the query, similarly the output slices, or maps, are not modified afterwards.