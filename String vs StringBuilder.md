String : 
1.Immutable
2.Thread Safe
3.Fixed Memory

StringBuilder : 
1.Mutable
2.Not a thread safe (If you want thread safe means go with stringBuffer).
3.Dynamic Memory

In String :
(==) check the memory Id is same(hash code value)
.equals() checks the content is same .
If we are cretaing the string use new means its skips the pool , we can able to pust it manually through .intern().
