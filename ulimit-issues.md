in case for ulimit issues look at 

```Macaulay2/m2/html.m2```
```
-	  ulimit = utest "-t 350" | utest "-m 850000"| utest "-v 850000" | utest "-s 8192";
+	  ulimit = utest "-t 350" | utest "-m 1850000"| utest "-v 1850000" | utest "-s 8192";
```