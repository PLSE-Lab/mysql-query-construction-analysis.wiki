##QueryStringAnalysis.rsc

This module analyzes query strings (parameter to mysql_query call). **Query Construction Patterns** are identified and the collection of all mysql_query calls are analyzed based on these patters.

***
###Query Construction Patterns
***

The following list contains all query construction pattern classifications and descriptions and examples of each pattern.
####QCP0 (Unclassified Query)

Query Construction Pattern 0 represents a query that either is not classified by any pattern, or requires further analysis to classify. Prior to referencing the control flow graphs, all queries except those in QG1 (completely static SQL string) are classified as QCP0. After all control flow analysis is complete, only queries that matched no other QCP remain classified as QCP0. 

####QCP1

Query Construction Pattern 1 includes all queries in Query Group 1 (completely static SQL string). These are classified prior to control flow graph analysis since they do not require it.  

**Example:**  
```php
$query = mysql_query("SELECT termid, title FROM terms);
```

####QCP2

Query Construction Pattern 2 includes cases where the parameter to the mysql_query call is a variable, and that variable is directly assigned a complete SQL string.  

**Example:**  
```php
$q = "SELECT id FROM Faq WHERE parent_id = 0 ORDER BY id"; 
$result0 = mysql_query ($q, $dbLink);
```  

####QCP3

Query Construction Pattern 3 is classified as cases where the parameter to the mysql_query call is a variable, and the SQL string contained in that variable is built through a series of assignments and no assignments are distributed over control flow structures.  

**Example:**  
```php
$q  = "SELECT * FROM Faq WHERE parent_id = 0 AND publish = 'y' ";
$q .= "ORDER BY list_order";
$result0 = mysql_query ($q, $dbLink);
```
####QCP4

Query Construction Pattern 4, includes cases where the parameter to mysql_query is a variable, and that variable can take on multiple possible queries distributed over control flow structures.  
**Example:**  
```php
if ($_POST["id"] == "")
    $query = "INSERT INTO students(fname, lname) VALUES(’$_POST[’fname’]’,’$_POST[’lname’]’)";
else
    $query = "UPDATE students SET fname = ’$_POST[’fname’]’, lname = ’$_POST[’lname’]’ where studentid = $_POST["id"]";
$res = mysql_query($query);
```

####QCP5

Query Construction Pattern 5 includes cases where either  
1. The parameter to the mysql_query call is a query string in Query Group 2  
2. The paremeter to the mysql_query call is a variable that is directly assigned a query string in Query Group 2.

**Examples**
```php
$query = mysql_query("SELECT title FROM semesters WHERE semesterid = $_POST[semester]");
```  
```php
$q = "SELECT * FROM Faq WHERE parent_id = $id";
$result = mysql_query ($q, $dbLink);
```



***
###Functions
***
to be written

