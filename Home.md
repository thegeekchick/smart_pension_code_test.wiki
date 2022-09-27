Welcome to the smart_pension_code_test wiki!

This is a basic log parser gem. It accepts a log file and sorts the results in descending order of number of page visits and descending order of number of unique page visits(by ips).

Code Logic: 
Each line of the Logfile is stored in an array, and the path and ip in the lines array are split and stored as 'path', 'ip' attributes of a log_meta class. A meta_collection is created by traversing each meta object and incrementing total counts if a particular path is occurred more than once. The unique key of the result set is set to true for a particular ip if the ip occurrence for that path is unique. The corresponding ips are also stored in the nested hash, which is sorted by total and by ip in descending. 

Test Driven Approach is used for development. 

















