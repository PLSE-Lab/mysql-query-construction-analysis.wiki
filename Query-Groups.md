## QueryGroups.rsc

This module contains the most basic analysis and serves as a foundation for other modules.
***
###Query Groups
***
One of the main focuses of this module is to classify queries into **Query Groups**(abbreviated **QG**). The following list contains all identified query groups and their descriptions. It should be noted that these classifications only care about what can be figured out about the query by looking at the mysql_query call directly. Other modules perform more detailed analysis.

####QG1
All queries in Query Group 1 are completely static SQL. For example: ````mysql_query("SELECT termid, title FROM terms")````
####QG2
Query Group 2 contains queries that are a mixture of static SQL and PHP variables, function calls, etc. For example: 
````mysql_query("DELETE FROM students WHERE studentid = $studentid LIMIT 1")````
####QG3
Query Group 3 contains all cases where the entire query is contained in a variable. For example: ```` mysql_query($query)````
####QG4
Query Group 4 is similar to QG3, but instead of a variable containing the query, an index of an array contains the query. For example: ````mysql_query($queries[0])````

***
###Functions
***
The following functions are provided by this module.

1. ````matchesQG1(Expr e)````, ````matchesQG2(Expr e)````, ````matchesQG3(Expr e)````, ````matchesQG4(Expr e)```` are pattern matchers that return true if the given mysql_query call matches a Query Group. ````unmatched(Expr e)```` returns true if the given mysql_query call matches no query groups.
2. ````getMSQCorpus()```` returns all calls to mysql_query found in the corpus, organized by system. ````getMSQCorpusList()```` does the same, but returns a single list. ````countMSQCorpus()```` counts the number of mysql_query calls in the corpus.
3. ````getQG(int n)```` gets all calls that match a particular Query Group. If n = 1, 2, 3, or 4, return all calls that match QG1, QG2, QG3, and QG4, respectively. If n = any other integer, return all unmatched calls. ````countQG()```` returns the counts of all Query Groups in each system in the corpus. 

