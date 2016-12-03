Not all fields are searched by the various query types.  For instance, it is not useful to index a defintion for a a "full string exact match" query on the definition as the vast majority of them are long enough that nobody would remember their exact text.

Here is a listing of the various fields indexed for searches with the various query types.

(editing in progress)

- contains
 -- all fields
- starts with - token
 -- all fields
- starts with - string
 -- rdfs:label, preferred_name, full_syn/NCI/PT
- ends with
 -- all fields
- exact match - token
 -- all fields
- exact match - string
 -- rdfs:label, preferred_name, full_syn/NCI/PT
- property value absent
- property value present
- property restriction absent
- property restriction present




